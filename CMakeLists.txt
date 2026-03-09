cmake_minimum_required(VERSION 3.10)
project(ClassAProject)

# Set the C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# List of source files
set(SOURCES main.cpp ClassA.cpp)

# Define the executable
add_executable(my_program ${SOURCES})
