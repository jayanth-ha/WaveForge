cmake_minimum_required(VERSION 3.16)
project(WaveForge LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_compile_options(-Wall -Wextra -Werror)

add_executable(waveforge
    src/main.cpp
)
