cmake_minimum_required(VERSION 3.20)

project(scacy LANGUAGES CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

file(GLOB_RECURSE SCACY_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
)

add_library(scacy ${SCACY_SOURCES})

target_include_directories(scacy PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_features(scacy PUBLIC cxx_std_23)

add_executable(scacy_dev
    dev/main.cpp
)

target_link_libraries(scacy_dev PRIVATE scacy)
