cmake_minimum_required(VERSION 4.2)
project(real_time_video_processing CUDA)

set(CMAKE_CUDA_STANDARD 17)

add_executable(real_time_video_processing main.cu)

set_target_properties(real_time_video_processing PROPERTIES
        CUDA_SEPARABLE_COMPILATION ON)
