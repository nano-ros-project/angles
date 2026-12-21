cmake_minimum_required(VERSION 3.16)
project(angles CXX)

# nano-ros port (see UPSTREAM.toml): the header-only `angles::angles` target,
# installed where upstream installs it (include/angles). Upstream's Python
# module is not ported. With ament_cmake on the path the package exports the
# target the ament way; without it, a plain CMake package config does the
# same, so `find_package(angles)` works in a colcon, rosup or plain CMake
# build alike.

find_package(ament_cmake QUIET)

add_library(angles INTERFACE)
add_library(angles::angles ALIAS angles)
target_include_directories(angles INTERFACE
  "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
  "$<INSTALL_INTERFACE:include/angles>")
target_compile_features(angles INTERFACE cxx_std_11)
install(TARGETS angles EXPORT export_angles)

# The ported headers, exactly the manifest's (scripts/nros/check-port.py).
set(_nros_headers
# nros:headers-begin
include/angles/angles.h
# nros:headers-end
)
foreach(_h IN LISTS _nros_headers)
  get_filename_component(_d "${_h}" DIRECTORY)
  string(REGEX REPLACE "^include/?" "" _d "${_d}")
  install(FILES "${_h}" DESTINATION "include/angles/${_d}")
endforeach()

if(ament_cmake_FOUND)
  ament_export_include_directories("include/angles")
  ament_export_targets(export_angles)
  ament_package()
else()
  include(CMakePackageConfigHelpers)
  install(EXPORT export_angles NAMESPACE angles:: FILE anglesTargets.cmake
    DESTINATION share/angles/cmake)
  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/anglesConfig.cmake"
    "include(\"\${CMAKE_CURRENT_LIST_DIR}/anglesTargets.cmake\")\n")
  write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/anglesConfigVersion.cmake"
    VERSION 1.15.0 COMPATIBILITY SameMajorVersion)
  install(FILES "${CMAKE_CURRENT_BINARY_DIR}/anglesConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/anglesConfigVersion.cmake"
    DESTINATION share/angles/cmake)
endif()
