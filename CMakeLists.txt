cmake_minimum_required(VERSION 3.16)

project(ToolKit LANGUAGES C CXX)

include(CTest)

add_subdirectory(ToolKit)
# The editor is maintained separately from the core library.
# add_subdirectory(Editor)
