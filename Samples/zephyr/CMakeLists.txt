# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.20.0)
#include($ENV{ZEPHYR_BASE}/cmake/app/boilerplate.cmake NO_POLICY_SCOPE)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(SAMPLES)

target_sources(app PRIVATE ../src/main.cpp)

# PlatformIO names object files after the source file name only, and LVGL 9.6 has two
# "vg_lite_matrix.c" files. Exclude the VGLite GPU driver, which is not used on STM32F429.
get_target_property(LVGL_SOURCES modules__lvgl SOURCES)
list(FILTER LVGL_SOURCES EXCLUDE REGEX "/src/libs/vg_lite_driver/")
set_property(TARGET modules__lvgl PROPERTY SOURCES ${LVGL_SOURCES})
