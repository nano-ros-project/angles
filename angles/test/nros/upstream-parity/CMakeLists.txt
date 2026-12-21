# The port's runtime test, built unchanged against the ROS 2 install's OWN
# `angles` (ros-humble-angles), the way an ament package reaches it:
# `find_package` + `ament_target_dependencies`. So the checks and the expected
# values are statements about upstream's behaviour, not only the port's.
# Run by .github/workflows/nros.yml, which also fails the job if a compile
# line reaches this repository's own `angles/include`.
cmake_minimum_required(VERSION 3.16)
project(angles_upstream_parity CXX)

find_package(ament_cmake REQUIRED)
find_package(angles REQUIRED)

add_executable(angles_upstream_runtime "${CMAKE_CURRENT_LIST_DIR}/../angles_port_runtime.cpp")
target_compile_features(angles_upstream_runtime PRIVATE cxx_std_17)
ament_target_dependencies(angles_upstream_runtime angles)
