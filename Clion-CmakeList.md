cmake_minimum_required(VERSION 3.14)
project(untitled4)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
set(OpenCV_FOUND 1)
find_package( OpenCV REQUIRED )


add_executable(untitled4  ./dlib/examples/test2.cpp)

include_directories(${OpenCV_INCLUDE_DIRS})
target_link_libraries(untitled4 ${OpenCV_LIBS})
set(pathToDlib ./dlib)
set(SOURCE_FILES ./dlib/examples/test2.cpp)
find_package(dlib REQUIRED)
include(${pathToDlib}/dlib/cmake)
target_link_libraries(untitled4 dlib::dlib)