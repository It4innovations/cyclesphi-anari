## Copyright 2025 Jefferson Amstutz
## SPDX-License-Identifier: Apache-2.0

## Establish Project ##

project(anari_library_cycles LANGUAGES CXX)

## Dependencies ##

find_package(anari 0.13.0 REQUIRED)

## Cycles definitions ##

add_definitions(
  -DCCL_NAMESPACE_BEGIN=namespace\ ccl\ {
  -DCCL_NAMESPACE_END=}
)

## Build device library ##

add_library(${PROJECT_NAME} SHARED)

include(GenerateExportHeader)
generate_export_header(${PROJECT_NAME}
  EXPORT_MACRO_NAME "CYCLES_DEVICE_INTERFACE"
)

target_sources(${PROJECT_NAME}
PRIVATE
  CyclesGlobalState.cpp
  Device.cpp
  Library.cpp
  Object.cpp
  XmlShaderGraph.cpp
  array/Array1D.cpp
  array/ObjectArray.cpp
  camera/Camera.cpp
  camera/Omnidirectional.cpp
  camera/Orthographic.cpp
  camera/Perspective.cpp
  frame/Frame.cpp
  frame/FrameOutputDriver.cpp
  geometry/Curve.cpp
  geometry/Geometry.cpp
  geometry/Isosurface.cpp
  geometry/MarchingCubes.cpp
  geometry/Mesh.cpp
  geometry/Sphere.cpp
  geometry/Tube.cpp
  light/Directional.cpp
  light/HDRI.cpp
  light/Light.cpp
  light/Point.cpp
  light/QuadLight.cpp
  light/Ring.cpp
  light/Sky.cpp
  light/Spot.cpp
  light/UnknownLight.cpp
  material/CyclesXmlMaterial.cpp
  material/HairMaterial.cpp
  material/Material.cpp
  material/MatteMaterial.cpp
  material/OSLMaterial.cpp
  material/PhysicallyBasedMaterial.cpp
  material/ToonMaterial.cpp
  renderer/Renderer.cpp
  sampler/Image1D.cpp
  sampler/Image2D.cpp
  sampler/Image3D.cpp
  sampler/Sampler.cpp
  sampler/SamplerImageLoader.cpp
  spatial_field/NanoVDBField.cpp
  spatial_field/SpatialField.cpp
  spatial_field/StructuredRegularField.cpp
  spatial_field/UnstructuredField.cpp
  spatial_field/VolumeImageLoader.cpp
  surface/Surface.cpp
  volume/FieldVolume.cpp
  volume/PrincipledVolume.cpp
  volume/TransferFunction1D.cpp
  volume/Volume.cpp
  world/Group.cpp
  world/Instance.cpp
  world/World.cpp
)

# CyclesPhi specific features: dense raw 3D voxel textures for structuredRegular spatial fields
# and scenes, materials and volume shaders loaded from Cycles XML files (see CYCLES_XML_PATH).
target_sources(${PROJECT_NAME}
PRIVATE
  XmlScene.cpp
  ${CMAKE_SOURCE_DIR}/cyclesphi/src/app/cycles_xml_bin.cpp
  ${CMAKE_SOURCE_DIR}/cyclesphi/src/app/cycles_xml_nodes.cpp
)
target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_CYCLESPHI)
if(WITH_CYCLES_PUGIXML)
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_PUGIXML WITH_SYSTEM_PUGIXML)
endif()

get_target_property(CYCLES_INCLUDE_DIRECTORIES cycles_bvh INCLUDE_DIRECTORIES)

target_include_directories(${PROJECT_NAME}
PRIVATE
  ${CMAKE_CURRENT_LIST_DIR}
  ${CYCLES_INCLUDE_DIRECTORIES}
  ${CMAKE_SOURCE_DIR}/cyclesphi/src
  $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)

include(CheckCXXCompilerFlag)
if(NOT MSVC)
  check_cxx_compiler_flag("-msse4.2" ANARI_CYCLES_HAS_SSE42)
endif()
if(ANARI_CYCLES_HAS_SSE42)
  target_compile_options(${PROJECT_NAME} PRIVATE -msse4.2)
endif()

# On ARM, Cycles turns its SSE code paths into NEON with sse2neon (WITH_SSE2NEON, set for
# the Cycles libraries in the cyclesphi directory). The Cycles headers which the device
# includes have to see the same definition.
get_directory_property(_cycles_definitions
  DIRECTORY ${CMAKE_SOURCE_DIR}/cyclesphi/src COMPILE_DEFINITIONS)
if("WITH_SSE2NEON" IN_LIST _cycles_definitions)
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_SSE2NEON)
endif()
unset(_cycles_definitions)

if(ANARI_CYCLES_USE_OPTIX)
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_OPTIX)
endif()
if(ANARI_CYCLES_USE_OIDN)
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_OPENIMAGEDENOISE)
endif()
if(WITH_CYCLES_OPENSUBDIV)
  # Lets the device warn when 'catmullClark' subdivision would silently
  # degrade to linear dicing in a build without OpenSubdiv.
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_OPENSUBDIV)
endif()
if(WITH_CYCLES_OPENVDB)
  # Must match the Cycles build: scene/image_vdb.h (included by
  # spatial_field/) changes layout with these defines.
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_OPENVDB)
  target_include_directories(${PROJECT_NAME} PRIVATE ${OPENVDB_INCLUDE_DIR})
endif()
if(WITH_CYCLES_NANOVDB)
  # Enables the native VDB volume path: the 'nanovdb' spatial field subtype
  # (KHR_SPATIAL_FIELD_NANOVDB) and structuredRegular filter="cubic"
  # (KHR_SPATIAL_FIELD_STRUCTURED_REGULAR_CUBIC). Both also need
  # WITH_CYCLES_OPENVDB (Cycles' VDBImageLoader converts through OpenVDB);
  # without VDB support the subtype warns and yields an invalid field, and
  # cubic falls back to linear.
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_NANOVDB)
  target_include_directories(${PROJECT_NAME} PRIVATE ${NANOVDB_INCLUDE_DIR})
endif()
if(WITH_CYCLES_OSL)
  # Enables the CYCLES_MATERIAL_OSL runtime path ('osl' material subtype,
  # material/OSLMaterial.cpp) and the session-wide OSL shading system
  # switch in Device.cpp. Without it the subtype warns and yields an
  # invalid material.
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_OSL)
  # scene/osl.h pulls in OSL (and its OpenImageIO/Imath) headers.
  target_include_directories(${PROJECT_NAME} PRIVATE ${OSL_INCLUDE_DIR})
endif()

# cyclesphi rafi (ANARI_CYCLES_USE_RAFI): multiGpu = "rafi". The library stays loaded until the
# process exits (-z nodelete), because it finalizes MPI from an atexit() handler.
if(WITH_CYCLES_RAFI)
  target_compile_definitions(${PROJECT_NAME} PRIVATE WITH_CYCLES_RAFI)
  target_link_libraries(${PROJECT_NAME} PRIVATE cycles_rafi_comm cycles_integrator)
  if(UNIX AND NOT APPLE)
    target_link_options(${PROJECT_NAME} PRIVATE "LINKER:-z,nodelete")
    # cuew defines the CUDA driver API (cuDeviceGetCount, ...) as function-pointer variables.
    # A CUDA-aware MPI (libopen-pal) or OIDN calls the real driver functions by the same names,
    # so these variables must never be exported, or those calls jump into data and crash.
    target_link_options(${PROJECT_NAME} PRIVATE "LINKER:--exclude-libs,libextern_cuew.a")
  endif()
endif()

target_link_libraries(${PROJECT_NAME}
PRIVATE
  anari::helium
  anari::anari
  cycles_device
  cycles_kernel
  cycles_scene
  cycles_session
  cycles_bvh
  cycles_subd
  cycles_graph
  cycles_util
  extern_sky
)

if(TARGET OpenImageIO::OpenImageIO)
  target_link_libraries(${PROJECT_NAME} PRIVATE OpenImageIO::OpenImageIO)
else()
  # Precompiled libraries, provided by the CyclesPhi dependency targets (when visible here,
  # otherwise they come transitively with the Cycles libraries).
  foreach(_dep bf::dependencies::openimageio bf::dependencies::opencolorio
                bf::dependencies::optional::pugixml)
    if(TARGET ${_dep})
      target_link_libraries(${PROJECT_NAME} PRIVATE ${_dep})
    endif()
  endforeach()
endif()

if(WIN32)
  target_link_libraries(${PROJECT_NAME} PRIVATE version)
endif()

if(APPLE)
  # System frameworks used by the Cycles libraries (the Metal device, the system
  # information of `util`). The Cycles applications link them through
  # `cycles_external_libraries_append`.
  target_link_libraries(${PROJECT_NAME} PRIVATE "-framework Foundation" "-framework IOKit")

  # Only export the entry points of the library. dyld coalesces exported weak symbols
  # (inline functions, template instantiations) across all images of a process, so
  # without this the Cycles inside this library is mixed with the Cycles of a host
  # application which has its own, such as Blender. The two are built with different
  # options (memory allocator), and the mix crashes on the first allocation.
  target_link_options(${PROJECT_NAME} PRIVATE
    "LINKER:-exported_symbol,_anari_library_cycles_new_library"
    "LINKER:-exported_symbol,_anariNewCyclesDevice"
  )
endif()

## ANARI query code generation ##

# device/json/ holds local copies of registry extensions (stems prefixed with
# 'cycles_') trimmed to the parameters this device actually implements; they
# take the place of the SDK registry files for the stems referenced by
# cycles_device.json.
file(GLOB LOCAL_EXTENSION_JSONS CONFIGURE_DEPENDS
  ${CMAKE_CURRENT_SOURCE_DIR}/json/*.json
)

anari_generate_queries(
  DEVICE_TARGET ${PROJECT_NAME}
  CPP_NAMESPACE anari_cycles
  JSON_DEFINITIONS_FILE ${CMAKE_CURRENT_SOURCE_DIR}/cycles_device.json
  JSON_ROOT_LOCATION ${CMAKE_CURRENT_SOURCE_DIR}/json
  JSON_EXTENSION_FILES "${LOCAL_EXTENSION_JSONS}"
)

# Directory the plugin is installed to, its cycles/ subdirectory is the root
# of the Cycles runtime paths (see Library.cpp).
if(WIN32)
  set(ANARI_CYCLES_PLUGIN_INSTALL_DIR ${CMAKE_INSTALL_BINDIR})
else()
  set(ANARI_CYCLES_PLUGIN_INSTALL_DIR ${CMAKE_INSTALL_LIBDIR})
endif()

## Precompiled GPU kernels ##

# Cycles registers every precompiled kernel (kernel_*.{cubin,ptx}.zst) with its
# delayed-install machinery; the artifact paths are only exposed through the
# DELAYED_INSTALL_FILES global property. Mirror the .zst files into
# <plugin dir>/cycles/lib in both the build and install trees — Library.cpp
# calls ccl::path_init() with the plugin-relative cycles/ root, and Cycles
# resolves kernels at path_get("lib/...").
if(WITH_CYCLES_CUDA_BINARIES)
  get_property(_delayed_install_files GLOBAL PROPERTY DELAYED_INSTALL_FILES)
  set(ANARI_CYCLES_KERNEL_FILES "")
  foreach(_f IN LISTS _delayed_install_files)
    if(_f MATCHES "/kernel_[^/]+\\.zst$")
      list(APPEND ANARI_CYCLES_KERNEL_FILES ${_f})
    endif()
  endforeach()
  list(REMOVE_DUPLICATES ANARI_CYCLES_KERNEL_FILES)
  unset(_delayed_install_files)

  if(NOT ANARI_CYCLES_KERNEL_FILES)
    message(FATAL_ERROR
      "WITH_CYCLES_CUDA_BINARIES is ON but no precompiled kernel artifacts "
      "were registered by the Cycles build (check the CUDA/OptiX toolchain "
      "detection output above)."
    )
  endif()

  # The .zst files are custom-command outputs owned by Cycles' kernel targets,
  # so depend on those targets (file-level dependencies do not cross
  # directories with the Makefile generator) and copy after they are built.
  # The plugin itself lives at ${CMAKE_BINARY_DIR}, so the build tree is
  # usable in place.
  add_custom_target(anari_cycles_gpu_kernels ALL
    COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/cycles/lib"
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
      ${ANARI_CYCLES_KERNEL_FILES} "${CMAKE_BINARY_DIR}/cycles/lib"
    COMMENT "Mirroring precompiled GPU kernels to cycles/lib"
    VERBATIM
  )
  foreach(_kernel_target cycles_kernel_cuda cycles_kernel_optix)
    if(TARGET ${_kernel_target})
      add_dependencies(anari_cycles_gpu_kernels ${_kernel_target})
    endif()
  endforeach()
  add_dependencies(${PROJECT_NAME} anari_cycles_gpu_kernels)

  install(FILES ${ANARI_CYCLES_KERNEL_FILES}
    DESTINATION ${ANARI_CYCLES_PLUGIN_INSTALL_DIR}/cycles/lib
  )
endif()

## Installation ##

install(TARGETS ${PROJECT_NAME}
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

# cyclesphi XML scene and shader templates, found at path_get("anari") (see
# XmlScene.h).
install(DIRECTORY ${CMAKE_SOURCE_DIR}/xml/
  DESTINATION ${ANARI_CYCLES_PLUGIN_INSTALL_DIR}/cycles/anari
)

if(APPLE AND WITH_CYCLES_DEVICE_METAL)
  # The Metal kernels are compiled at runtime from the kernel sources. Cycles reads them
  # from path_get("source"), which Library.cpp points next to the device:
  # <device directory>/cycles/source/{kernel,util}, the layout Blender installs to
  # scripts/addons_core/cycles/source. (The install rules of Cycles itself are excluded,
  # see the top-level CMakeLists.txt.)
  install(DIRECTORY
    ${CMAKE_SOURCE_DIR}/cyclesphi/src/kernel
    ${CMAKE_SOURCE_DIR}/cyclesphi/src/util
    DESTINATION ${ANARI_CYCLES_PLUGIN_INSTALL_DIR}/cycles/source
    FILES_MATCHING PATTERN "*.h" PATTERN "*.metal"
  )
endif()