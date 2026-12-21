# A plain CMake consumer of the INSTALLED package: `find_package(angles)` and
# link `angles::angles`, then the port's runtime test. Run by the `install`
# job of .github/workflows/nros.yml.
cmake_minimum_required(VERSION 3.16)
project(angles_consumer CXX)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
find_package(angles REQUIRED)
add_executable(consumer_runtime "${CMAKE_CURRENT_LIST_DIR}/../angles_port_runtime.cpp")
target_link_libraries(consumer_runtime PRIVATE angles::angles)
