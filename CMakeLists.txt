# 
# 
#
cmake_minimum_required(VERSION 3.16)

#
#
#
project(xvcd)
enable_language(C CXX)

#
add_compile_options(-Werror)
add_compile_options(-Wall)
add_compile_options(-Os)
add_compile_options(-g)
add_compile_options(-lftdi)

# Test Executables
add_executable(xvcd)

# Subdirectories

#
#
#
target_sources(xvcd
  PRIVATE
    linux/src/io_ftdi.c
    linux/src/xvcd.c

  PUBLIC
    FILE_SET HEADERS
    BASE_DIRS
      linux/src
    FILES
      linux/src/io_ftdi.h
)

target_link_libraries(xvcd
  PRIVATE
    libftdi1
)
