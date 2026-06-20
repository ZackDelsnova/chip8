cmake_minimum_required(VERSION 3.16)
project(chip8)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(SDL3 "C:\\devlibs\\SDL3")

set(SDL3_INCLUDE_DIR "${SDL3}/include")
set(SDL3_LIBRARY_DIR "${SDL3}/lib/x64")

file(GLOB_RECURSE SOURCE_FILES
    src/*.cpp
)

add_executable(chip8 ${SOURCE_FILES})

target_include_directories(chip8 PRIVATE ${SDL3_INCLUDE_DIR})
target_link_directories(chip8 PRIVATE ${SDL3_LIBRARY_DIR})

target_link_libraries(chip8 PRIVATE SDL3.lib)

