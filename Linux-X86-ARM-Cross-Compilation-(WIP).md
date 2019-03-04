<!--TOC-->

# Table of Contents
* [Requirements](#requirements)
* [Getting the Compilator tools](#getting-the-compilator-tools)
* [Building GMP](#building-gmp)
* [Building MPFR](#building-mpfr)
* [Building Boost](#building-boost-optional)
* [Configuring CGAL](#configuring-cgal)
* [Setting up a testsuite](#setting-up-a-testsuite)

<!--TOC-->

## Requirements

- [GMP] [sources][GMP sources]
- [MPFR] [sources][MPFR sources]
- [Boost] headers
- GCC G++
- [CGAL] [sources][CGAL sources]

[GMP]: https://gmplib.org/
[MPFR]: http://www.mpfr.org/
[Boost]: http://www.boost.org/
[CGAL]: https://www.cgal.org/
[MSYS2]: http://www.msys2.org/

[GMP sources]: https://gmplib.org/#DOWNLOAD
[MPFR sources]: http://www.mpfr.org/mpfr-current/#download
[CGAL sources]: https://www.cgal.org/download/last

## Getting the Compilator tools
The first step for cross-compiling a library to arm is to get the right tools for it:
```bash
> sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
```
Those are the c and c++ compilators that will take care of the cross-compilation to a 32bit arm platform.

For 64bit:

```bash
> sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
```

In the rest of this walkthrough, we will use the 32bit tools. For 64bit do the exact same thing but replacing arm with aarch64.
## Building GMP
In the GMP sources dir, do the following:
```bash
> CC=/usr/bin/arm-linux-gnueabihf-gcc ./configure --prefix=${GMP_PATH} --enable-shared --host=${TARGET_TRIPLET}

> make
> make install
```
- `${TARGET_TRIPLET}` represents the machine you are targeting. It is of the form cpu-company-system. basically,
  - `aarch64-linux-gnu` for a 64bit arm Linux device, or
  - `arm-linux-gnu` for a 32bit arm Linux device.

## Building MPFR
This is very similar to building GMP. 
In the MPFR sources dir, do the following:

```bash
> CC=/usr/bin/arm-linux-gnueabihf-gcc ./configure --prefix=${MPFR_PATH} --enable-shared --host=${TARGET_TRIPLET} --with-gmp=${GMP_PATH}

> make
> make install
```
## Building Boost (Optional)
You only need this if you intend to use CGAL_Core, otherwise the header only version of boost is sufficient.

Get the sources and go in the sources directory.
in here, type those:
- `./bootstrap.sh`
- Edit *project-config.jam* and replace `using gcc` by: `using gcc : arm : arm-linux-gnueabihf-g++ ;`
-  `./bjam install toolset=gcc-arm --prefix=${Boost_DIR}`



## Configuring CGAL
Now that we have the dependencies built, we can configure CGAL.
First we will create a `toolchain.cmake` file, containing the paths needed by CMake.
Create this file at ${TOOLCHAIN_FILE_PATH}:
```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER /usr/bin/arm-linux-gnueabihf-gcc)
set(CMAKE_CXX_COMPILER /usr/bin/arm-linux-gnueabihf-g++)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

set(GMP_INCLUDE_DIR ${GMP_PATH}/include)
set(GMP_LIBRARIES ${GMP_PATH}/lib/libgmp.so)

set(MPFR_INCLUDE_DIR ${MPFR_PATH}/include)
set(MPFR_LIBRARIES ${MPFR_PATH}/lib/libmpfr.so)

set(Boost_INCLUDE_DIR ${BOOST_PATH})
```

Once we have this, we call cmake:
```bash
> cmake -DCMAKE_TOOLCHAIN_FILE=${TOOLCHAIN_FILE_PATH} -DWITH_CGAL_Core=FALSE -DCMAKE_CXX_FLAGS=-std=c++11 -DCGAL_test_cpp_version_RUN_RES=0 -DCGAL_test_cpp_version_RUN_RES__TRYRUN_OUTPUT=201103L -DWITH_CGAL_Qt5=FALSE /path/to/cgal/sources
```
CGAL is now ready to be used with an arm application. 

Notes:
- If you ommit `-DCGAL_test_cpp_version_RUN_RES__TRYRUN_OUTPUT=201103L`, you will have to run cmake twice..
- The options `-DCMAKE_CXX_FLAGS=-std=c++11 -DCGAL_test_cpp_version_RUN_RES=0 -DCGAL_test_cpp_version_RUN_RES__TRYRUN_OUTPUT=201103L` allow to use the C++11 standard. When CGAL is compiled with a C++11 compiler, the library Boost.Thread is no longer required, and Boost libraries can be used header-only. There is one exception: `CGAL_Core` still requires Boost.Thread. That is why we use the cmake option `-DWITH_CGAL_Core=FALSE`, to disable `CGAL_Core`. If you need `CGAL_Core`, then you will have to cross-compile Boost, and then set the appropriate CMake variables. Some packages have more dependencies. If you wish to use them, you will have to cross-compile them too.

## Setting up a testsuite
This section explains how to set up a testsuite that will cross-compile the tests on an x86 machine and run them on an arm machine (a Raspberry Pi 3B running on Raspbian) via ssh.

### Setup sshd
First of all, setup ssh on the machine. From the [official RPi manual](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md), you can do it graphically :
- Launch Raspberry Pi Configuration from the Preferences menu
- Navigate to the Interfaces tab
- Select Enabled next to SSH
- Click OK

or in a shell:
```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```
From now on, everything should be done on the x86 machine. To set it up:
```bash
cd ~/.ssh
ssh-keygen -o
ssh-copy-id -i [your generated key] [user@hostname]
```

You can test it by running `ssh [user@hostname]` to see if you can connect.


### Install CGAL dependencies
```bash
sudo apt-get install cmake libboost1.62-all-dev libgmp-dev libmpfr-dev

```

### The toolchain to use
The toolchain that we use for a testsuite contains more information than the one use donly for cross-compilation :
```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER /usr/bin/arm-linux-gnueabihf-gcc)
set(CMAKE_CXX_COMPILER /usr/bin/arm-linux-gnueabihf-g++)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

set(CMAKE_CXX_FLAGS "-Wno-psabi -std=c++11 -DCGAL_DO_NOT_USE_BOOST_MP" CACHE STRING "")

set(CGAL_test_cpp_version_RUN_RES 0)
set(CGAL_test_cpp_version_RUN_RES__TRYRUN_OUTPUT 201103L)

set(SSH TRUE)
set(SSH_HOST user@host)

set(Boost_INCLUDE_DIR ${BOOST_PATH})
set(Boost_THREAD_LIBRARY_RELEASE ${BOOST_LIB_PATH}/libboost_thread.so)

set(BUILD_TESTING ON CACHE BOOL "")

#set(WITH_tests ON CACHE BOOL "")
set(WITH_CGAL_Qt5 OFF CACHE BOOL "")

set(CGAL_DISABLE_GMP ON CACHE BOOL "")
set(CGAL_HEADER_ONLY ON CACHE BOOL "")
set(CMAKE_BUILD_TYPE Release CACHE STRING "")

set(WITH_LEDA ON CACHE BOOL ON)
set(LEDA_INCLUDE_DIR ${LEDA_PATH}/incl/)
set(LEDA_LIBRARIES ${LEDA_LIB_PATH}/libleda_numbers.so)

```
Notes :
 - `-Wno-psabi` is used to silent a warning in GCC 7 about a depreciation.
 - `set(SSH TRUE)` will tell the tests to execute remotely. 
 - in `set(SSH_HOST user@host)`, `user` is the remote user and host the IP of the host.
 - ${BOOST_LIB_PATH} is the path to the cross-compiled libraries of BOOST
 - `set(CGAL_DISABLE_GMP ON CACHE BOOL "")` is needed to use LEDA instead of GMP+MPFR. We use LEDA in this testsuite by choice, it is not a requirement.
 - ${LEDA_LIB_PATH} the path to the cross-compiled libraries of LEDA
