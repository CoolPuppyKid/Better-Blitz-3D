cmake_minimum_required(VERSION 3.16)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if (MSVC)
add_compile_options(/arch:AVX2) # this is SIMD optimizations flag, very cool for performance and stuff
endif()

set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_INSTALL OFF CACHE BOOL "" FORCE)
add_subdirectory(vendor/glfw)

project(blitz)

file(GLOB_RECURSE BLITZ_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/blitz/*.cpp")

add_executable(blitz ${BLITZ_SOURCES})

target_include_directories(blitz PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include/")
target_link_libraries(blitz PRIVATE glfw)