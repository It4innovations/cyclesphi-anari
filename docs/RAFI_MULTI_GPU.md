# Data-parallel multi-GPU rendering in cyclesphi with rafi

Status: prototype, OptiX only. Opt-in:

- ANARI device (Blender): `CYCLES_ANARI_MULTI_GPU=rafi` or the device parameter
  `multiGpu = "rafi"`, every rank started by `mpirun`.
- Cycles standalone app: `mpirun -n N cycles --rafi --device OPTIX ... scene.xml` (or
  `CYCLES_RAFI=1`).

Without it, cyclesphi renders on one device exactly as before. Built only with the CMake option
`ANARI_CYCLES_USE_RAFI=ON` (it defines `WITH_CYCLES_RAFI`).

References:

- rafi: <https://github.com/ingowald/rafi> (Apache-2.0), used at commit
  `7a7bb9316b4d909f6d728d04e0b1c46bebbb4768`.
- The rafi paper, arXiv 2605.30294 (<https://arxiv.org/html/2605.30294v1>). Section numbers
  below refer to this paper.

## 1. Goal and model

One scene is rendered by N GPUs, on one node or on many. Each GPU keeps only part of the
ray-tracing acceleration structures; intersection queries are forwarded to the GPUs that hold
the parts a ray can hit, and the hits come back. Shading stays on the GPU that owns the path.

The model is **one MPI rank per GPU**, also on a single node (kino: 2 ranks for 2x Quadro RTX
6000). The ray exchange is done by rafi itself: its device-side ray queue
(`rafi::DeviceInterface::emitOutgoing`) and its host-side collective
`rafi::HostContext::forwardRays()` (destination sort, `MPI_Alltoall` of the counts,
`MPI_Isend`/`MPI_Irecv` of the device buffers). rafi is MPI only and passes device pointers to
MPI, so it needs a CUDA-aware MPI. There is no in-process path; rafi does not offer one.

### How the ranks get the scene: every rank builds the same scene

There were two options:

- **(a)** every rank runs the application and builds the same scene (`mpirun -n N blender -b
  ...` or `mpirun -n N cycles --rafi scene.xml`);
- **(b)** Blender on rank 0 only, and headless worker ranks that receive the scene from it.

I chose **(a)**:

- It is what batch schedulers expect. Slurm (`srun`) and PBS (`mpiexec`) start N identical
  processes, one per GPU, on any number of nodes, with no master/worker roles, no scene
  transfer protocol and no special start-up order.
- It needs no second scene representation. The Cycles scene of every rank comes from the same
  code path (Blender sync through ANARI, or the XML reader), so object, geometry and primitive
  ids are identical on all ranks. A hit returned by another rank (`object`, `prim`, `u`, `v`,
  `t`, `type`) is valid on the path owner unchanged, which is what keeps shading local.
- Loading is parallel: each rank reads the scene from the (shared) file system itself.
  With (b), rank 0 would serialize the whole scene and send it to every worker, which for
  Moana means tens of GB through one process.
- Its cost is host memory: every rank holds the full scene on the host. That is fine for one
  rank per node, and for several ranks per node when the application is lean (Cycles itself
  holds about 45 GB of host memory for Moana); it is the limit with Blender (Sec 8).

**Interactive GUI session (the (b)-like path).** On a workstation the user runs one Blender with
a GUI. Two ways to use rafi there:

1. Today: export the scene with `CYCLES_XML_PATH` (Sec 7) from the GUI Blender and render it
   with `mpirun -n N cycles --rafi scene.xml`. Or start the GUI Blender itself as rank 0 of an
   MPI job (`mpirun -n 1 blender file.blend : -n 1 blender -b file.blend --python render.py`);
   that works as long as every rank renders the same frames (a final render, not the
   viewport).
2. Later: a worker mode of the standalone app (`cycles --rafi-worker`) that receives the
   Cycles scene from rank 0 instead of building it. The pieces exist: the XML writer
   (`scene/scene_write_xml.cpp`, which writes the whole Cycles scene after the device update)
   and the XML reader. Rank 0 would write the scene to a shared directory (or broadcast the
   buffer) at each render, the workers would read it and join the epoch. The exchange itself
   needs no change, only the same object order on all ranks, which the writer/reader pair
   keeps. The viewport would additionally need the workers to follow every reset of rank 0's
   session, so that all ranks run the same renders.

## 2. Scene split

The acceleration structures are split by **objects** (instances), and with them the
`KernelObject` array (Sec 2.3). Everything else the device uploads (vertices, indices,
attributes, shaders, lights and the light tree, image textures) is still replicated.

### 2.1 Assignment (`GeometryManager::rafi_assign_owners()`, `scene/geometry.cpp`)

`Scene::device_update()` calls it before the object indices are assigned. Each `Object` gets
`rafi_owner` (the rank whose top level structure holds it, or -1 for all ranks) and each
`Geometry` gets `rafi_ranks`, the bit mask of the ranks that build its bottom level structure.

- **Spatial object split (default).** Recursive bisection of the object centers along the
  longest axis of their bounds, weighted by an estimated acceleration-structure cost (160 bytes
  per instance plus the BLAS cost, `primitives * 64` bytes, divided by the number of instances
  of the geometry). The ranks are split in proportion at every level, so any number of ranks
  works. The part of a rank is a compact region of the scene, so most rays stay on their rank
  or meet only one other part. A geometry whose instances fall into several parts is built on
  each of those ranks (`Geometry::rafi_ranks`); for Moana 39.5 % of the split BLAS cost is on
  both ranks of a 2-rank split, against 0 % for the geometry split.
- **Geometry split** (`CYCLES_RAFI_SPLIT=geometry`, the first version): every geometry with all
  its instances on one rank, longest processing time first on the cost. Groups of identical
  geometry (same content key: type, primitive count, instance count, name hash, vertex
  samples, sum of the instance translations) go to the same rank, so the result does not
  depend on the order in which the application created the geometry.
- **Replication.** Lights and geometry with volume shaders, BSSRDF (SSS) shaders or shaders
  that trace rays themselves (AO, bevel) are on every rank (those queries run locally inside
  shading, Sec 9). The cheapest geometry, up to `CYCLES_RAFI_REPLICATE` (default 0.01) of the
  total cost, is replicated too: it costs little memory and a ray that can only hit replicated
  geometry is never forwarded.
- **Deterministic on every rank.** The split only depends on the scene content and the object
  order, which the application gives to every rank identically. An order-independent checksum
  of the assignment is compared across ranks (`MPI_Allreduce` min and max); if the ranks
  disagree, everything is replicated and a warning is printed instead of rendering a wrong
  image. New objects of an interactive update are assigned incrementally.
- The OptiX device builds a BLAS only on the ranks in `Geometry::rafi_ranks`, and the TLAS of a
  rank contains only its own and the replicated objects (`device/optix/device_impl.cpp`).
- Logged as `rafi: split by object (spatial): ...`, `rafi: rank r: N geometries, M objects, P
  primitives, est. acceleration structures X GB` and `rafi: replicated on all ranks: ...`.

### 2.2 Routing (`GeometryManager::rafi_build_routing()`)

See Sec 3.

### 2.3 The KernelObject array split across the ranks

The `KernelObject` array (256 bytes per object) is the largest array of an instanced scene:
8.7 GiB for the 36.5 million objects of Moana, on every GPU, and on a full 24 GB GPU it was the
array that Cycles moved to mapped host memory, so every shading fetch of an object went over
PCIe. With the objects split, each rank keeps only the `KernelObject`s it needs
(`ObjectManager::rafi_order_objects()`, `rafi_update_split()`, `scene/object.cpp`):

- **Resident on every rank:** objects of replicated geometry; objects whose shading may be
  evaluated for a hit that is not a closest hit of a path: emission (light sampling and MIS
  read the object), transparent shadows (the shadow shading of transparent hits), true
  displacement and hair transparency (evaluated at scene update with an object of the
  geometry); one **template object** per geometry; and every object whose `KernelObject`
  differs from its template in a member that is not in the record below.
- **Resident on its owner only:** all other objects.
- **Order.** The objects are ordered (stable, so identically on every rank) with the objects
  resident everywhere first and one block per rank after them. The device array reserves the
  address range of all objects plus the proxy slots, and maps physical memory only to the
  ranges resident on the rank and to the proxy slots: `device_memory::sparse_ranges`, CUDA
  virtual memory management (`cuMemAddressReserve`, `cuMemCreate`, `cuMemMap` in pages of the
  allocation granularity, 2 MiB), implemented in `cyclesphi/src/rafi/rafi_mpi.cu` (the module
  that has the CUDA driver API) and used by `GPUDevice::generic_alloc()`/`generic_copy_to()`
  through `device_sparse_memory`. The kernels index the array with global object ids as before;
  an access to an object that is not resident would fault, so the rule above must hold.
- **Record with the hit.** A closest hit found on another rank comes back as
  `RafiClosestResult`: the hit plus a `RafiObjectRecord` (the transform, random number,
  cryptomatte id, pass id, alpha, color, particle index, attribute map offset and the template
  object, 88 bytes), so a result still fits into the 112-byte payload of one 128-byte rafi
  message. The attribute map offset is in the record because objects with attributes of their
  own (Moana's `instanceId`) have an attribute map each. MERGE rebuilds the `KernelObject` from the
  template, the record and the inverse transform computed again, writes it into a **proxy slot**
  (`rafi_proxy_base + 2 * path + parity`, two per path, alternating, so that the previous hit of
  the path stays valid while the next one is merged) together with the object flags, and the
  path goes on with the proxy object: shading reads the `KernelObject` and `object_flag` of the
  proxy as of any object.
- **Global ids on the wire.** Rays sent to other ranks carry the global object of their
  self-intersection test (`object_rafi_global()`, `kernel/geom/object.h`): the closest rays in
  `rafi_ray_write()`, the shadow rays when they are set up in shading.
- Disabled with motion blur or motion passes (the motion arrays are indexed by object), or with
  `CYCLES_RAFI_SPLIT_OBJECTS=0`.
- Logged as `rafi: objects split: rank 0 keeps N of M KernelObjects (...)`.

This follows the paper's ownership idea (Sec 4.3: the data is where the owner is) for the
per-instance data, but keeps the shading on the path owner: only the part of the instance data
that differs between instances travels with the hit. It is the approach of
"instance data with the hit" rather than "move the path to the data". Sec 10 has the
remaining shading data.

## 3. Routing: only to ranks whose part a ray can hit

`rafi_build_routing()` builds a **routing grid** after the object bounds are computed.

**Large objects** are taken out first: objects larger than the core region of the scene (the
box of the 1st to 99th percentile of the split objects' centers per axis) along at least two
axes. Up to 64 of them (the largest) are tested as boxes (ray-box test, rank mask per box)
before the grid walk; `CYCLES_RAFI_LARGE=0` puts them into the grid. A few huge objects (the
Moana ocean plane spans 800 km) would otherwise stretch the grid so that the island falls into
a handful of cells.

The grid covers the bounds of the other split objects, with `CYCLES_RAFI_GRID_CELLS` cubic cells
(default 2^21, at most 1024 along an axis). Each cell stores a 64-bit mask of the ranks owning an
object whose bounds overlap it; the last mask is "always", for objects without usable bounds.

When a query is emitted (`emit_queries` in `cyclesphi/src/rafi/rafi_mpi.cu`), the ray is
walked through the grid with a 3D DDA between `tmin` and `tmax` (`tmax` is the local hit
distance for closest rays), and the masks of the cells it crosses are OR-ed; the walk stops as
soon as all other ranks are in the mask. The ray is emitted once per destination rank. Shadow
rays already blocked by the local part are not sent at all.

The masks limit this to 64 ranks. The statistic `ranks per ray` in the log is the average
number of destinations per query. Logged as `rafi: routing grid X x Y x Z over (...), cells
occupied per rank ..., P % of the occupied cells shared by several ranks; L large objects as
boxes`.

## 4. Work split and the reduction

Every rank renders the **image rows `y % N == rank`** with all their samples
(`integrator_init_from_camera()` returns early for the other rows, using `rafi_rank` and
`rafi_size` in `KernelIntegrator`). Interleaved rows balance the load well (sky and ground are
shared evenly), every pixel gets exactly the samples it gets on one GPU, and every rank works
in every render.

At the end of every render (`render_work.tile.write`), `PathTrace::rafi_reduce_render_buffers()`
copies the render buffers to the host, zeroes the rows of the other ranks, and sums them over
all ranks (`MPI_Allreduce`). Every pixel then holds the passes of the rank that rendered it,
exactly as a single GPU has them, so denoising, the output driver and Blender see a normal
full image on every rank. The rows of the other ranks are never written by this rank's kernels,
so the progressive renders of the ANARI device (one render per Blender frame, accumulating)
stay correct: those rows are zeroed again before the next sum.

An earlier version split the **samples** of every pixel across the ranks (Cycles' sample
subset) and scaled the passes in the sum. That broke with the ANARI device, which renders one
sample per frame: one rank had nothing to render, skipped the collective, and the job hung.

## 5. The exchange (rafi)

The integrator is unchanged except for the two intersection stages, which
`PathTraceWorkGPU::enqueue_path_iteration()` replaces when rafi is active:

| step | where | what |
|---|---|---|
| LOCAL | owner GPU, OptiX raygen | Trace against the local TLAS, keep the local result, write a `RafiRay` (80 bytes: origin, direction, tmin, tmax = local hit, time, visibility, self-intersection ids, path index, flags) per active path. The path is parked in the state `RAFI_PENDING_CLOSEST` / `RAFI_PENDING_SHADOW`. |
| exchange | exchange thread, all ranks | One rafi round (below): queries to the ranks whose cells the ray crosses, traced there with the REMOTE raygen, results back. |
| MERGE | owner GPU, CUDA | Walk the per-ray list of remote results and merge them into the local one; build the proxy object of a hit on another rank's object (Sec 2.3); queue the path for the intersection kernel again. |
| FINISH | owner GPU, CUDA | The rest of Cycles' intersection kernel on the merged hit (`integrator_intersect_closest<use_precomputed_hit>`, shadow sort and queueing). |

**Overlap with the render thread** (`CYCLES_RAFI_ASYNC`, default 1). A request is submitted to
the exchange thread and the render thread goes on: the parked paths are not scheduled
(`get_most_queued_kernel()` skips the two pending kernels), so it runs the other queued kernels
(shading, the other intersection kind, camera ray generation of new work tiles) meanwhile. At
the start of every scheduling step it polls the requests and runs MERGE + FINISH of the ones
that are done; it waits only when nothing else is queued. One request per kind (closest,
shadow) can be in flight; a second one of the same kind first finishes the pending one. The
compaction of shadow paths is skipped while shadow rays are pending, and pending closest rays
are finished before the main paths are compacted. `CYCLES_RAFI_ASYNC=0` gives the blocking
behaviour of the first version.

**Exchange thread.** Each rank has one thread that owns the rafi context and runs rounds in
lock step with all other ranks (rafi's `forwardRays()` is a collective):

0. `MPI_Allreduce` of the state of all ranks: epoch (render), pending requests, quit. A round
   forwards rays only when all ranks have begun the same epoch and some rank has a request.
   Ranks with nothing to send still take part and serve the others.
1. All requests of this rank that are waiting (closest and shadow rays together) go into rafi's
   outgoing queue: `emitOutgoing(msg, dest)` per destination of the routing grid. A message is
   128 bytes: kind, source rank, ray index, and the ray or the result as payload.
2. `forwardRays()`: rafi sorts the queue by destination (CUB radix sort, paper Sec 3.2.1),
   exchanges the counts (`MPI_Alltoall`, Sec 3.2.2), sends the payload with
   `MPI_Isend`/`MPI_Irecv` on device memory, and swaps the queues (Sec 3.2.3).
3. The incoming queries are gathered by kind and traced on this rank's GPU by the REMOTE
   raygen (`Device::rafi_trace()`: its own stream and copy of the launch parameters, chunked
   by the proxy shadow-state capacity). The results are emitted back to the source rank.
4. `forwardRays()` again: the results reach the owners.
5. The results are written into the request's result array, linked per ray (`head`/`next`
   lists, so any number of ranks can answer one ray), and the render thread is woken up.

Two MPI communicators are used (the exchange thread's, and the render thread's for the
reduction and the setup collectives), so MPI is initialized with `MPI_THREAD_MULTIPLE`. rafi's
queues are sized per epoch to `(N-1) * 2 * max_num_paths` messages (closest and shadow rays of
one round), the maximum over all ranks, so no ray is ever dropped.

**No device-wide synchronization.** All exchange work (rafi's sort, the emit, gather and
deliver kernels, the copies of the counters) runs on one non-blocking CUDA stream of the
exchange thread and is synchronized with `cudaStreamSynchronize()` on that stream only; the
REMOTE raygen has its own stream too. `cudaMalloc`/`cudaFree` and `cudaDeviceSynchronize()`
would wait for the render thread's kernels and serialize the two threads.

**rafi is vendored with patches** (`cyclesphi/src/rafi/extern/rafi`, commit `7a7bb93`,
Apache-2.0, the changes are listed in `rafi/implementation.h`): persistent sort buffers (keys,
values, CUB temporary storage, the per-rank begin offsets and a pinned host copy), allocated
once and grown when needed, instead of `cudaMalloc`/`cudaFree` in every `forwardRays()`; all
work on `HostContext::stream`; the radix sort limited to the bits of the rank count; the sorted
queue swapped in instead of copied back; the `MPI_Allreduce` of the global ray count optional
(`HostContext::countRaysAcrossAllRanks`, off: the exchange thread does not need it); no
owl/OptiX dependency.

**Profiling.** `CYCLES_RAFI_PROFILE_ROUNDS=first:last` calls `cudaProfilerStart()` /
`cudaProfilerStop()` around those rounds, for `nsys profile --capture-range=cudaProfilerApi`;
the phases of a round are NVTX ranges (`rafi round ...`, `emit`, `forward queries`,
`trace incoming`, `forward results`, `deliver`).

**Closest hits.** The local hit bounds the remote search (`tmax`). MERGE takes the closest
remote hit, with a deterministic tie-break on (t, object, prim), so the result does not depend
on the order in which results arrive.

**Shadow rays.** Any-hit queries with transparency. The remote side records transparent hits
into a proxy shadow state and returns up to `INTEGRATOR_SHADOW_ISECT_SIZE_GPU` hits, their
count and the throughput, or "blocked". MERGE: blocked anywhere means blocked; otherwise the
hits are merged, deduplicated on (object, prim), the closest are kept, counts are summed (so
Cycles' transparent-bounce limit still applies) and throughputs multiplied.

## 6. How this follows the rafi paper

| paper | here |
|---|---|
| Sec 2.3, 2.4: device side `emitOutgoing(ray, dest)` into an outgoing queue, host side `forwardRays()` as a collective that returns the global count | Used as is: rafi's `DeviceInterface<Msg>` and `HostContext<Msg>` (`rafi::createContext`), with a 128-byte message type. |
| Sec 3.2.1: destination sort | rafi's own (CUB radix sort). The destinations come from the routing grid. |
| Sec 3.2.2: counts with `MPI_Alltoall`, payload with point-to-point sends | rafi's own. CUDA IPC over NVLink within a node (OpenMPI smcuda), the interconnect between nodes. |
| Sec 3.2.3: swap of the in/out queues | rafi's own; the incoming queue is read from rafi's `pRaysIn`. |
| Sec 4.1, 4.3: a forwarded ray carries its whole integration state and is shaded where the data is | **Deviation.** Only the intersection query goes to other ranks, and only the hit comes back; the path and its shading stay on the owner. Shading data is replicated (Sec 2), so any rank can shade any hit, and Cycles' integrator state (dozens of SoA arrays indexed by path) never has to move. The objects of different ranks overlap in space (Moana's instances are interleaved), so a ray may need several ranks, and the closest hit is a min-reduction over them. |
| Sec 2.4: rays are dropped when a queue is full | **Deviation.** Queues are sized for the worst case, nothing is dropped. |
| Sec 5.1: intra-node exchange over NVLink | Same (CUDA IPC through the CUDA-aware MPI). |
| Sec 5.3: barney's ray-queue cycling, one exchange per wave | Same structure: one rafi round per closest-ray wave and per shadow-ray wave of each rank. |
| Sec 6: future work: overlap of exchange and compute, NCCL | Same open points (Sec 10). |

## 7. Running it

### Build

- CMake: `-DANARI_CYCLES_USE_RAFI=ON` (needs OptiX); `-DRAFI_SOURCE_DIR=` empty uses the
  vendored, patched rafi in `cyclesphi/src/rafi/extern/rafi` (Sec 5); `-DRAFI_CUDA_ARCHITECTURES=75`
  (the GPUs' SM); `-DMPI_C_COMPILER=<CUDA-aware mpicc>`. On kino:
  `build/build_cyclesphi_rafi.sh` builds `build/cyclesphi-anari` and installs to `install/`
  (the ANARI library and `install/bin/cycles`); the same build without rafi is unchanged
  (`multiGpu` = `none`, `unified` or `rafi`).
- The standalone app is the `cycles` target (`cyclesphi/src/app`), built with the same options.
- A CUDA-aware MPI. On kino: OpenMPI 5.0.8 under `/scratch/jar091/anari/install/openmpi`
  (`build/ompi_install.sh`),
  configured with `--with-cuda=/usr/local/cuda-13.5
  --with-cuda-libdir=/usr/local/cuda-13.5/lib64/stubs --disable-dlopen --disable-mpi-fortran`.
  `--disable-dlopen` puts the CUDA components into `libmpi`/`libopen-pal`, so the ANARI plugin
  (loaded with `dlopen` by Blender) needs no MPI plugins of its own.
- Two link details matter (both are in the CMake files):
  - cuew defines the CUDA driver API (`cuDeviceGetCount`, ...) as function-pointer variables.
    `libopen-pal` imports the real functions by the same names, so the linker would export
    cuew's variables and MPI (and OIDN) would call into data and crash.
    `-Wl,--exclude-libs,libextern_cuew.a` keeps them local.
  - The ANARI plugin finalizes MPI from an `atexit()` handler, so it is linked with
    `-z nodelete`.
- At start-up each rank makes its GPU current (node-local rank from the launcher's environment,
  modulo the number of GPUs) **before** `MPI_Init_thread`. OpenMPI's smcuda sets up CUDA IPC
  during `MPI_Init` on the current context; without one it printed "Failed to create
  accelerator ipc_stream stream" and staged every device buffer through host memory, which
  made each `forwardRays()` about 7x slower.

### Environment variables (all ranks; pass them with `mpirun -x`)

| variable | default | meaning |
|---|---|---|
| `CYCLES_RAFI_SPLIT` | object | `geometry`: the geometry split instead of the spatial object split (Sec 2.1) |
| `CYCLES_RAFI_REPLICATE` | 0.01 | fraction of the total acceleration-structure cost replicated (cheapest geometry first) |
| `CYCLES_RAFI_SPLIT_OBJECTS` | 1 | 0: keep the whole `KernelObject` array on every rank (Sec 2.3) |
| `CYCLES_RAFI_GRID_CELLS` | 2097152 | cells of the routing grid (Sec 3) |
| `CYCLES_RAFI_LARGE` | 1 | 0: large objects go into the grid instead of being tested as boxes |
| `CYCLES_RAFI_ASYNC` | 1 | 0: the render thread waits for every exchange (Sec 5) |
| `CYCLES_RAFI_HEADROOM_MB` | estimate | device memory kept free for the exchange buffers (Sec 9) |
| `CYCLES_RAFI_PROFILE_ROUNDS` | off | `first:last`: `cudaProfilerStart/Stop` around those rounds (Sec 5) |

### Standalone app + XML + mpirun (no Blender)

1. Export a scene to Cycles XML with stock Blender 5.3, the blender-anari add-on and the
   cycles ANARI device: `CYCLES_XML_PATH=<out.xml> CYCLES_XML_EXIT=1 blender -b file.blend
   --python render.py`. `Scene::device_update()` writes `<out.xml>` and `<out.xml>.bin` (the
   arrays) after the first full device update and exits. No blenderphi build is needed. The
   legacy `cyclesphi/src/app/io_export_cycles_xml.py` is a Blender 2.7x add-on (mesh only,
   `tessfaces`, `register_module`) and does not run in Blender 5.3.

   For large scenes the writer is streamed and objects are compact: the XML text is written in
   pieces (never the whole document in memory), and objects that differ only in their
   per-instance values (transform, random id, pass id, color, alpha, dupli coordinates, the
   values of their object attributes) are written as one `<object_prototype>` per distinct set
   of the other sockets plus one `<object_table>`: 96-byte records in `.xml.bin`, and the
   attribute values in a second blob. Objects with array sockets (motion) are written as full
   `<object>` elements. For Moana (36M objects) a full `<object>` element per object made the
   writer's DOM about 125 GB (Blender peaked at 298 GB RSS) and the XML 28 GB, which every rank
   would have had to parse; the compact form (46 MB of XML) is read in 45 s per rank. The old writer also stored
   object attributes under a name prefixed with a pointer, so shaders reading `instanceId`
   did not find it; the table stores the real name.
2. Render on N GPUs:

   ```sh
   mpirun -n 2 --bind-to none cycles --rafi --device OPTIX --background \
     --samples 512 --width 1920 --height 804 --bvh-type static \
     --output out.png scene.xml < /dev/null
   ```

   Rank 0 writes the image; the other ranks are quiet. `--bvh-type static` (or
   `CYCLES_ANARI_BVH_TYPE=static`) builds compacted fast-trace BVHs. Redirect stdin: mpirun
   forwards it to rank 0.

### Blender (ANARI device) under mpirun

```sh
export CYCLES_ANARI_MULTI_GPU=rafi CYCLES_ANARI_USE_GPU=OPTIX
mpirun -n 2 --bind-to none -x CYCLES_ANARI_MULTI_GPU -x CYCLES_ANARI_USE_GPU -x LD_LIBRARY_PATH \
  blender -b --factory-startup file.blend --python render.py < /dev/null
```

Every rank renders the same frames; only rank 0 should write the result (the test script
checks `OMPI_COMM_WORLD_RANK`, `PMI_RANK` or `SLURM_PROCID`).

### Slurm (multi-node), standalone app

```sh
#!/bin/bash
#SBATCH --job-name=cycles-rafi
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=8          # one rank per GPU
#SBATCH --gpus-per-node=8
#SBATCH --cpus-per-task=8
#SBATCH --time=01:00:00

module load OpenMPI/5-CUDA            # the CUDA-aware MPI cyclesphi was built with
export LD_LIBRARY_PATH=$HOME/cyclesphi-rafi/lib:$LD_LIBRARY_PATH
export OPTIX_CACHE_PATH=$SCRATCH/optix-cache   # shared: the kernels compile once

# Every rank loads the same scene from the shared file system and takes the GPU
# local_rank % gpus_per_node. Rank 0 writes the image.
srun --mpi=pmix --cpu-bind=cores \
  $HOME/cyclesphi-rafi/bin/cycles --rafi --device OPTIX --background \
    --samples 1024 --width 3840 --height 1608 --bvh-type static \
    --output $SLURM_SUBMIT_DIR/scene_${SLURM_JOB_ID}.png $SCRATCH/scene/scene.xml
```

With PBS the same works with `mpiexec -n $((NODES*8)) --map-by ppr:8:node`. Between nodes,
rafi's point-to-point sends go over the interconnect; a CUDA-aware MPI with GPUDirect RDMA
(UCX) avoids staging through host memory.

## 8. Results on kino (2x Quadro RTX 6000, NVLink, OptiX)

OpenMPI 5.0.8 (CUDA-aware, smcuda with CUDA IPC), one rank per GPU, `--bind-to none`.

**Classroom, standalone app + XML** (exported from Blender 5.3 as above, 960x540, 64 spp, no
denoising; render time as reported by the app, scene load excluded):

| ranks (GPUs) | render | image vs 1 rank | forwarding (rank 0) |
|---|---|---|---|
| 1 (1), no rafi | 1.19 s | reference | |
| 2 (2) | 3.92 s | PSNR 85.3 dB, 0.001 % of pixels differ by more than 1/255 | 383 rounds, 2.99 s; 0.90 destination ranks per query |
| 4 (2 GPUs, 2 ranks each) | 6.95 s | PSNR 85.3 dB | 324 rounds, 4.93 s; 2.74 destination ranks per query |

The tiny differences come from the order of floating-point operations in the merge of
transparent shadow hits; the closest-hit merge is deterministic.

**Classroom, Blender + ANARI device under mpirun** (same settings, 64 Blender frames of one
sample each):

| ranks | render (Blender) | image vs 1 rank |
|---|---|---|
| 1, no rafi | 6.9 s | reference |
| 2 | 14.6 s | PSNR 87.4 dB |

The classroom scene fits on one GPU, so rafi is pure overhead there: every wave of every rank
costs one rafi round (two `forwardRays()`, about 4 ms each, plus the state allreduce), and the
ANARI device adds one render-buffer reduction per frame (2457 rounds for 64 frames).

Two problems found on the way, both fixed:

- Without a current CUDA context at `MPI_Init`, OpenMPI fell back to host staging: the same
  2-rank classroom render took 19.4 s (18.4 s forwarding, 27 ms per `forwardRays()`), the
  4-rank one 109 s.
- The sample split (Sec 4) hung with the ANARI device.

**Moana Island, standalone app + XML** (greens view, 1920x804, 512 spp, static BVH, no
denoising, EXR output). The scene was exported from Blender 5.3 with the cycles ANARI device
(36,484,608 objects, 18,798 geometries; the export took 11.7 min at 180 GB peak RSS and wrote a
46 MB XML and a 23.6 GB `.xml.bin`). Load is the XML reader (`TIME load`), BVH build is the
scene update before the first sample (session total minus render time: acceleration
structures, uploads, images, light tree), path tracing is the render time of the app, total is
the wall clock of the job. RSS and GPU memory are the peaks sampled every 2 s.

| run | load | BVH build | path tracing | total | peak RSS per rank | GPU memory per GPU | rays through the exchange (rank 0) | destination ranks per query | rounds | forwarding (rank 0 / rank 1) |
|---|---|---|---|---|---|---|---|---|---|---|
| m1: 1 rank, no rafi | 62 s | out of GPU memory after 224 s | - | 234 s (failed) | 105 GB | 23.7 GB | - | - | - | - |
| m2: 2 ranks, rafi | 45 / 47 s | 219 s | 1032 s (2.02 s/spp) | 1275 s | 106 / 106 GB | 23.9 / 23.9 GB | 1.26 G closest + 0.66 G shadow | 0.80 / 0.83 | 11466 | 821 s / 645 s |
| reference: 1 GPU, static BVH, Blender/ANARI (unified memory build) | | | 389 s (0.76 s/spp) | 771 s | 177 GB | | | | | |
| reference: old p2p 2-GPU version, dynamic BVH, Blender/ANARI | | | about 489 s | 875.6 s | 200 GB | | | | | |
| reference: barney, 2 GPUs | | | | 436 s | | | | | | |

- **The split works and makes Moana fit.** Without rafi the standalone app runs out of GPU
  memory on one 24 GB GPU (this copy has no unified-memory fallback; the 1-GPU reference used
  the unified-memory build). With 2 ranks each GPU builds about half of the acceleration
  structures (rank 0: 9377 geometries, 22.6M objects, 66.6M primitives; rank 1: 9375
  geometries, 13.9M objects, 88.4M primitives; est. 7.34 GB each, 0.93 GB replicated), and
  both GPUs are still full (23.9 GB): shading data is replicated (Sec 9).
- **The exchange dominates.** Of 1032 s of path tracing, rank 0 spent 821 s in
  `forwardRays()` rounds (409 s for the queries, 406 s for the results) and 648 s waiting for
  the exchange; 11466 rounds, about 72 ms per round. Each rank traced 1.5-1.6 G incoming
  queries (184 s / 361 s). The routing grid is dominated by the ocean plane (365x365x2 cells
  over about 11 km); the island falls into a few cells, so a query goes to 0.8 other ranks on
  average and the routing removes little. That makes it 2.7x slower than the single GPU with
  unified memory, and 2.9x slower than barney. Sec 10 lists the exchange costs to remove
  (persistent buffers, fewer collectives, overlap); a routing grid over the occupied region
  (or per-object bounds instead of cells) is the next one for Moana.
- **Host memory:** 106 GB per rank (the whole Cycles scene on every rank), against 177 GB for
  one Blender process. The XML reader is not the limit any more (see below).
- An earlier run of m2, before the background fix below, took 959 s path tracing, 1233 s in
  total, with 783 s / 659 s forwarding and 11463 rounds.

**Moana, exchange speed step by step** (same view, 64 spp, `build/moana/hd/cyclesphi_rafi/
moana_step.sh <tag> 2 64`, numbers of rank 0 / rank 1; m2 above is the baseline, at 512 spp).
Path tracing is the render time of the app; ms per round is the forwarding time divided by the
rounds; waiting is the time the render thread waited for the exchange.

| step | change | path tracing | s/spp | rounds | forwarding | ms per round | destination ranks per query | waiting | total | GPU memory | RSS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| m2 | baseline (512 spp) | 1032 s | 2.02 | 11466 | 821 / 645 s | 72 / 56 | 0.80 / 0.83 | 648 s | 1275 s | 23.9 GB | 106 GB |
| a1 | vendored rafi: persistent buffers, own stream, no device syncs, no ray-count allreduce | 97.1 s | 1.52 | 1378 | 51.5 / 53.6 s | 37 / 39 | 0.83 / 0.85 | 47.3 s | 331 s | 23.9 GB | 106 GB |
| a3 | routing grid over the island, large objects as boxes, 2^21 cells | 87.8 s | 1.37 | 1380 | 53.6 / 42.4 s | 39 / 31 | 0.82 / 0.84 | 49.3 s | 346 s | 23.9 GB | 106 GB |
| a4 | spatial object split | 94.8 s | 1.48 | 1374 | 39.9 / 61.5 s | 29 / 45 | 0.61 / 0.90 | 36.3 s | 354 s | 23.9 GB | 106 GB |
| a5 | overlap of exchange and kernels, closest + shadow in one round | 70.4 s | 1.10 | 1325 | 36.6 / 48.3 s | 28 / 36 | 0.61 / 0.90 | 27.4 s | 329 s | 23.9 GB | 106 GB |

- a1-a3 used the geometry split (`CYCLES_RAFI_SPLIT=geometry`) and `CYCLES_RAFI_ASYNC=0`, a4
  the object split with `CYCLES_RAFI_ASYNC=0`; a5 is the default configuration.
- The routing grid of a1 spanned the 800 km ocean plane (rank 0 in 50 % of the cells); from a3
  on it covers the island (179x149x80 cells). With the geometry split 51.7 % of the occupied
  cells are still shared by both ranks (the instances of different geometry interleave
  everywhere), so the destinations per query barely change. The spatial split makes the cells
  disjoint (0.3 % shared), but the cost-balanced bisection gives rank 1 a dense region of 20M
  instances that occupies 0.2 % of the cells and rank 0 the rest of the island (19.1 %): rays of
  rank 1 leave its small region and almost always cross rank 0's (0.90), rays of rank 0 need
  rank 1 less often (0.61).
- The time per round halved with a1 (persistent buffers, no `cudaFree`/`cudaDeviceSynchronize`
  that waited for the render thread). The remaining round time is mostly waiting for the
  slower rank to trace its incoming rays (the rounds are collective).
- **Profile of a round** (nsys, rounds 200-203 of a 16 spp run with the object split,
  `CYCLES_RAFI_PROFILE_ROUNDS=200:204`, NVTX ranges of the exchange thread). Rank 1: 227 ms for
  4 rounds; `forward queries` 68 ms, `trace incoming` 71 ms, `forward results` 66 ms, `emit`
  13 ms, `deliver` 9 ms. Rank 0 spends its `forward results` time (74 ms) while rank 1 traces,
  and the other way round. The rafi kernels themselves are small (radix sort 0.3 ms, rearrange
  2.4 ms, gather 4.2 ms, deliver 5 ms, emit 2-5 ms for the 4 rounds); the forwarding phases are
  mostly waiting for the other rank inside the collective (the `MPI_Alltoall` of the counts),
  i.e. for its emit or its tracing of the incoming rays. The round is bound by the remote
  tracing and the imbalance between the ranks, not by moving the data.
- "total" includes 45 s of XML loading and about 180 s of scene update (BVH builds, uploads,
  light tree); the 1-GPU reference has no comparable standalone number (m1 runs out of GPU
  memory).

**Moana, KernelObject array split (Sec 2.3)** (64 spp, default configuration otherwise = a5):

| step | path tracing | s/spp | rounds | forwarding | destination ranks per query | waiting | total | GPU memory (nvidia-smi peak) | RSS |
|---|---|---|---|---|---|---|---|---|---|
| a5 | 70.4 s | 1.10 | 1325 | 36.6 / 48.3 s | 0.61 / 0.90 | 27.4 / 36.1 s | 329 s | 23.9 / 23.9 GB (full) | 108 GiB |
| b3 | 52.3 s | 0.82 | 1340 | 33.5 / 30.8 s | 0.61 / 0.90 | 27.6 / 52.7 s | 355 s | 22.5 / 22.5 GB | 97 GiB |
| b5 (512 spp) | 394.8 s | 0.77 | 9142 | 249.7 / 244.3 s | 0.61 / 0.90 | 191.9 / 169.5 s | 689 s | 22.5 / 22.5 GB | 97 GiB |

RSS here is the `/usr/bin/time` maximum of a rank (the 106 GB in the tables above is the
2-second sampled peak). b5 is the full 512 spp render with the final configuration and
`--log-level debug`: against the baseline m2 path tracing went from 1032 s to 395 s (2.6x) and
the total from 1275 s to 689 s, 27 ms per round (rank 0). The 1-GPU static Blender/ANARI
reference needs 389 s of path tracing (0.76 s/spp) and 771 s in total, barney on 2 GPUs 436 s in
total, so 2 ranks now match one GPU in path tracing time and beat it in total time, but do not
yet scale beyond it: the rounds are bound by the remote tracing and the imbalance of the split
(rank 1 sends 0.90 destinations per query), see Sec 10.

- Rank 0 keeps 16.5M of the 36.5M KernelObjects (38805 on every rank: replicated geometry,
  emissive and transparent objects, the templates), plus 2.36M proxy slots: of the 9.26 GiB
  `objects` buffer (including the proxy slots) rank 0 maps 4.50 GiB and rank 1 5.33 GiB;
  `object_rafi_template` 64 / 80 MiB of 139 MiB. No object differs from its template once the
  attribute map offset is in the record.
- Before, the GPUs were full and Cycles had moved the largest arrays to mapped host memory
  (the a1 debug log: `objects` 8.7 GiB, `tri_verts` 4.8 GiB and two float images of 2.0 and
  1.5 GiB "in host memory"), so shading fetched them over PCIe. With the split the KernelObjects
  are in device memory and path tracing is 26 % faster, but the GPUs are still full: the b5
  debug log still lists `tri_verts` 4.83 GiB, `attributes_float3` 3.73 GiB, `tri_vindex`
  1.61 GiB, the float images (2.0 + 1.52 GiB), `tri_shader` 0.55 GiB, `curve_segments`,
  `object_prim_offset`, `volume_tree_root_ids` and many byte images "in host memory", and
  1.83 GiB per GPU are kept free for the exchange buffers (Sec 9). These are the next arrays
  to split (Sec 10).
- The image matches a5 (PSNR 55.4 dB after the view transform, equal mean); see the
  correctness notes in Sec 9 for the floating point differences of proxies.

**Image.** The standalone EXR is linear; it was put through the view transform of the
references (AgX, Medium High Contrast, exposure +1.0) with stock Blender
(`build/moana/hd/cyclesphi_rafi/exr_view.py`; on the 1-GPU reference EXR it reproduces the
reference PNG within 1/255). Panels: rafi 2 ranks | 1 GPU static | barney
(`moana_hd_rafi_xml2_vs_1gpu_static_vs_barney_q92.jpg`).

| comparison | PSNR | pixels differing by more than 1/255 |
|---|---|---|
| m2 vs 1 GPU static (Blender/ANARI) | 7.4 dB | 100 % |
| m2 vs barney | 6.9 dB | 100 % |
| 1 GPU static vs barney (for scale) | 24.6 dB | 82.7 % |
| classroom, compact XML: 2 ranks vs 1 rank | 102.3 dB | 0.000 % |

m1 vs m2 could not be compared on Moana (m1 ran out of GPU memory); on classroom the 2-rank
image matches the 1-rank one. **The Moana XML render does not match the Blender render**: the
geometry and the camera are right, but the image is brighter and hazy (mean 0.76 against 0.40
after the view transform; the directly seen sky differs too, so the background shading is
already wrong). The differences come from the XML round trip, not from rafi:

- Fixed: the ANARI device builds the background in `scene->default_background` and renames it
  (`anari_background_source`), so the writer stored it under a pointer name and the reader made
  a new shader; the scene background stayed the default (black sky). The reader now reads it
  into `default_background`.
- Fixed, not yet in the Moana numbers above: the writer stores shader graphs after
  `ShaderGraph::finalize()`, including the `mix_closure_weight` nodes and their links to the
  closures' `surface_mix_weight` inputs; the reader now skips them so that finalize builds them
  again. A 16-spp check lowered the mean from 0.76 to 0.70 only.
- Open: the remaining difference (light export, image color spaces and the other finalized
  graph parts are the suspects; area lights are written twice, once with default strength).
  The timings depend on it only through the ray counts.

## 9. Limitations

- Queries made **inside shading** are local only: SSS random walk, AO and bevel nodes, MNEE,
  the camera volume-stack initialization, the dedicated light intersection (light linking).
  Geometry that needs them is replicated instead of split.
- **Shading data is replicated** on every GPU except the `KernelObject` array: vertices,
  indices, attributes and their maps, curves, images, the light tree and the background
  importance map are on every GPU, and the whole scene on every rank's host. Host memory grows
  with the number of ranks per node (Sec 10).
- **Proxy objects are rebuilt in floating point.** The inverse transform of a proxy is computed
  again on the GPU (`transform_inverse_impl`), the host computes it with the AVX2 code path, so
  the normals of proxy hits can differ in the last bits from those of a resident object. On
  classroom (2 and 4 ranks against 1 rank) 0.008 % and 0.011 % of the pixels differ by more than
  1/255 (PSNR 73.7 and 72.4 dB); with `CYCLES_RAFI_SPLIT_OBJECTS=0` the images match to 105.3 and
  103.1 dB as before.
- The memory saving of the object split needs CUDA virtual memory management (checked at run
  time with `CU_DEVICE_ATTRIBUTE_VIRTUAL_MEMORY_MANAGEMENT_SUPPORTED`; without it the array is
  allocated whole and the split still renders correctly). It is disabled with motion blur and
  motion passes.
- Adaptive sampling is not supported (its filter reads neighbouring rows, which belong to
  other ranks until the reduction).
- At most 64 ranks (64-bit destination masks). rafi's queues need
  `(N-1) * 2 * max_num_paths * 128` bytes per rank, plus the incoming rays and results; the CUDA
  device keeps an estimate of all exchange buffers free when the scene is uploaded
  (`CYCLES_RAFI_HEADROOM_MB` overrides it). For many ranks a smaller `max_num_paths` or a
  bounded fan-out would be needed: the estimate is 1.7 GB for 2 ranks and grows with N-1.
- Epochs are collective: every rank must run the same renders (final renders, the same
  frames). The viewport is not supported.
- The render buffers are summed through host memory at the end of every render (for the
  ANARI device: every frame).
- Replicated geometry with baked shadow transparency is counted once per rank that traces it
  (the duplicate transparent hits are removed, the baked throughput is not).
- OptiX only; the CUDA backend has no REMOTE raygen.

## 10. Open problems and next steps

1. **The rest of the shading data.** After the `KernelObject` array, the largest replicated
   arrays of Moana per GPU are `tri_verts` (4.8 GiB), `attributes_float3` (3.7 GiB),
   `attributes_map` (2.2 GiB, one map per object with `instanceId`), the images (3.5 GiB of float
   images, 0.6 GiB of byte images), `tri_vindex` and `attributes_normal` (1.6 GiB each), the
   background importance map (1 GiB) and `tri_shader` (0.5 GiB). Options, in the order I would
   try them:
   - **Per-object attribute maps.** 36M maps that differ only in the offset of `instanceId`:
     store the per-object attribute values in an object-indexed array and let objects share
     the map of their geometry. That removes most of `attributes_map` without any exchange.
   - **Geometry data with the hit ("shade on the owner" for the geometric part).** The rank
     that finds the hit also computes what shading needs from the triangle: position,
     geometric and smooth normal, uv and the derivatives, and the attribute values the shaders
     of that geometry read (the attribute requests are known per shader). They go back with the
     hit, as the object record does now, and `tri_verts`, `tri_vindex`, `attributes_*` of the
     split geometry stay only on the ranks in `Geometry::rafi_ranks`. Needs a variable-size
     result (a second rafi context or several messages per hit) and a ShaderData setup from
     the record instead of from the primitive. This is the paper's ownership model (Sec 4.3)
     applied to the data the path needs, while the path state stays at home.
   - **Textures.** Images are used by shaders on the owner of the path, so they cannot follow
     the geometry split. Within a node they can be distributed with CUDA virtual memory over
     NVLink (peer mappings of the other GPUs' pages, as the unified-memory mode of this device
     does with managed memory, Jaros et al.), or tiled and cached with on-demand tile loading
     (the usual approach of production renderers); between nodes a texture cache with
     on-demand tile requests through the same exchange.
   - The background importance map (1 GiB) is the conditional CDF of a large HDRI: a lower
     resolution for the CDF only would remove most of it.
2. **Load balance of the spatial split.** The cost-balanced bisection gives one rank a dense
   region that occupies 0.2 % of the grid cells; its rays almost always need the other rank
   (0.90 destinations per query). A split that also bounds the spatial extent of each part, or
   more parts than ranks with the parts interleaved (k-d tree with 4-8 leaves per rank), would
   lower the destinations per query; the BVH memory balance has to stay within the GPU size.
3. **The collective round.** A round waits for the slowest rank to trace its incoming rays.
   Merging the result exchange of round k with the query exchange of round k+1, and letting a
   rank trace incoming queries while its own requests are in flight, would hide that.
4. **Host memory per rank with Blender.** Every Blender rank holds the whole Blender scene. A
   worker mode of the standalone app (Sec 1) would leave a single Blender.
