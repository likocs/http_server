# 规定最小版本
cmake_minimum_required(VERSION 2.8)

# 项目名称
project(thttpd)

# 添加可执行文件
add_executable(thttpd.out main.cpp http.cpp custom_handle.cpp)

# 1. 打开 C++11 开关
add_definitions(-std=c++11)

# 2. 推荐：显式告诉 CMake 这是 CXX 项目
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 链接线程支持库
target_link_libraries(thttpd.out pthread)