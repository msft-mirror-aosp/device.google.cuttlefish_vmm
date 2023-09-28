cmake_minimum_required(VERSION 3.22)
project(gfx-streaming-kit)

# The shared library will search for `.so` dependencies
# in the same directory as the file. This is useful to
# find libc++.so.1
set(CMAKE_BUILD_WITH_INSTALL_RPATH true)
set(CMAKE_INSTALL_RPATH "$ORIGIN")
add_library(gfxstream_egl_headers INTERFACE)
target_include_directories(gfxstream_egl_headers INTERFACE "egl/api")

add_subdirectory(gfxstream)