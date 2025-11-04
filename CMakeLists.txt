cmake_minimum_required(VERSION 3.10)  # 4.0 is too high; latest stable minimum is 3.x
project(MyCppProject)

set(CMAKE_CXX_STANDARD 14)

add_executable(demo demo.cpp)
add_executable(number number.cpp)
