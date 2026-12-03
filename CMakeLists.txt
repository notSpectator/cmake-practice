cmake_minimum_required(VERSION 3.20)

project(SystemsEngineering LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(systems_app
    src/main.cpp
    src/math_utils.cpp
)

target_include_directories(systems_app PRIVATE include)
