**Draft**

# How to use CGAL with CMake

Since CGAL-4.12, it should be as simple as:
```cmake
find_package(CGAL)
add_executable(my_executable my_source_file.cpp)
target_link_libraries(my_executable CGAL::CGAL)
```
And for the other CGAL libraries, if they are needed, it the same. For example, for CGAL_Core and CGAL_Qt5:
```cmake
target_link_libraries(my_executable CGAL::CGAL CGAL::CGAL_Core CGAL::CGAL_Qt5)
```
# How to use CGAL without CMake

- Document `-DCGAL_HEADER_ONLY`

# TODO
- Document that we use special compiler flags:
  - `-frounding-math` with gcc
  - `/fp:strict /fp:except-` with MSVC

  Actually, we should probably try to switch to using pragmas instead of those flags.

