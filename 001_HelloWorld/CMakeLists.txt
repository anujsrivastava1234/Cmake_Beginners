# cmake ..
# cmake -S .. -G .
# cmake --build .
# ./Executable

cmake_minimum_required(VERSION 3.22)

project(Executable 
        VERSION 1.0.0 
        LANGUAGES C CXX)

add_executable(Executable main.cpp)
