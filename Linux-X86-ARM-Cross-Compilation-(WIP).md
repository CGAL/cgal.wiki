<!--TOC-->

# Table of Contents
* [Requirements](#requirements)
* [Getting the Compilator tools](#getting-the-compilator-tools)
* [Building GMP](#building-gmp)
* [Building MPFR](#building-mpfr)
* [Building Boost (Optional)](#building-boost-optional)
* [Configuring CGAL](#configuring-cgal)
* [Setting up a testsuite](#setting-up-a-testsuite)
  * [Setup sshd](#setup-sshd)
  * [Install CGAL dependencies](#install-cgal-dependencies)
  * [The infrastructure](#the-infrastructure)
    * [The .autocgalrc file](#the-autocgalrc-file)
    * [The CMake initialization scripts](#the-cmake-initialization-scripts)
    * [CGAL-I](#cgal-i)
    * [CGAL-git](#cgal-git)
    * [The ssh directory](#the-ssh-directory)
    * [RELEASE_NR and last_release_id](#release_nr-and-last_release_id)
    * [list_test_packages](#list_test_packages)
    * [autotest_cgal_with_ctest](#autotest_cgal_with_ctest)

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

In the rest of this walkthrough, we will use the 32bit tools. For 64bit do the exact same thing but replacing `arm-linux-gnueabihf` with `aarch64-linux-gnu`.

## Building GMP
In the GMP sources dir, do the following:
```bash
> CC=/usr/bin/arm-linux-gnueabihf-gcc ./configure --prefix=${GMP_PATH} --enable-shared --host=${TARGET_TRIPLET}

> make
> make install
```
- `${TARGET_TRIPLET}` [represents the platform on which the code will eventually run][triplets]. It is of the form machine-vendor-os. basically,
  - `aarch64-linux-gnu` for a 64bit arm Linux device, or
  - `arm-linux-gnueabihf` for a 32bit arm Linux device.

[triplets]: https://wiki.osdev.org/Target_Triplet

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

Get the sources and go in the sources directory. In here, type those:
- `./bootstrap.sh`
- Edit *project-config.jam* and replace `using gcc` by: `using gcc : arm : arm-linux-gnueabihf-g++ ;`
-  `./bjam install toolset=gcc-arm --prefix=${Boost_DIR}`



## Configuring CGAL
Now that we have the dependencies built, we can configure CGAL.
First we will create a `toolchain.cmake` file, containing the paths needed by CMake.
Create this file at `${TOOLCHAIN_FILE_PATH}`:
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
### The infrastructure
To set up the testsuite, you will need an infrastructure similar to the one used with [`autotest_cgal`]: 
a directory (here we call it called `CGAL_ROOT`) contains 
- a configuration file named `.autocgalrc`
- a symbolic link named `CGAL-I`
- a symbolic link named `CGAL-git`
- a directory called `ssh` 
- a directory called `AUTOTEST_LOGS`
- 2 files called `RELEASE_NR` and `last_release_id`
- an optional file called `list_test_packages`
- a shell script called `autotest_cgal_with_ctest`

[`autotest_cgal`]: https://github.com/CGAL/cgal/wiki/Scripts#autotest_cgal

The following sections will detail the use for all those things. 

`autotest_cgal_with_ctest` will get environment variables from `.autocgalrc` and according to them and its own arguments, it will launch a testsuite taken from a release or a git branch, and run it locally or remotely. The logs generated by those testsuites are stored in `AUTOTEST_LOGS`.

#### The .autocgalrc file
This is the configuration file. Here is what can be written in it:
- CGAL_TESTER="Name"

Name is the name that will be displayed in the second column of the testsuite result page. It is the name of the computer that launched the testsuites.
- REFERENCE_PLATFORMS_DIR="Path"

Path is the path to a directory containing all the cmake initialization scripts for the testsuite. It must be a relative path from CGAL_ROOT. See next section for more information. 
- BUILD_HOSTS="localhost raspberry ..."

Defines the machine that will host the associated testsuites. `localhost` is associated to local testsuite, any other host will be associated to testsuites launched through a docker container.
- COMPILERS_`host`="compiler"

One line for each host. `host` is one of the hosts given to `BUILD_HOSTS`, `compiler` is the name of the associated compiler.
- PROCESSORS_`host`="n"

One line for each host. `host` is one of the hosts given to `BUILD_HOSTS`,`n` is the number of cores that should be used to run the testsuites of `host`.
- DEPS_DIR="dir"

This is only useful if you specified a host not called `localhost`. `dir` is the path to a directory containing all the cross compiled dependencies of CGAL, organized with the headers in a sub-directory called `include` and the libraries in a sub-directory called `lib`.
- UPLOAD_RESULT_DESTINATION="dest"

`dest` is the address that will be used to publish the results through SSH. If you omit this line, it will default to the usual destination on the GeometryFactory server.

example:

```
CGAL_TESTER="testmachine"
REFERENCE_PLATFORMS_DIR="CGAL-REF"
BUILD_HOSTS="raspberry localhost"
COMPILERS_localhost="Ubuntu-gcc-7"
COMPILERS_raspberry="Debian-stable-arm-linux-gnu-32bits"
PROCESSORS_localhost="6"
PROCESSORS_raspberry="3"
DEPS_DIR="/home/3rdPartyLibs/RPi_libs"
UPLOAD_RESULT_DESTINATION="user@host:incoming"
```
#### The CMake initialization scripts
In `${REFERENCE_PLATFORMS_DIR},` there must be one file per platform tested (understand each processor of each host). Each file is called `${PLATFORM}.cmake`, and contains the cmake initialization for the associated platform.
In it, you can set the values for the interesting CMake variables with this syntax:
```
SET(variable value CACHE type "")
```
This file is used to populate the cache (`CMakeCache.txt`).

If you are setting up a remote host, some options must be in the file for the SSH system to work:
```
SET(CMAKE_TOOLCHAIN_FILE "/cgal_root/toolchain.cmake" CACHE PATH  "")
.
.
.
set(CGAL_RUN_TESTS_THROUGH_SSH TRUE  CACHE BOOL "")
set(SSH_HOST user@address  CACHE STRING "")
```
The value of `SSH_HOST` is what is used for the scp and ssh calls during the tests. This is why we need the `ssh` directory explained later.
Note that in that case, `CGAL_ROOT` will be mounted as a volume in the docker container at `/cgal_root`, and therefore every path should be absolute path from `/cgal_root`. Symlinks won't work in here, except for `CGAL-git` because it is expected and managed internally, so to set a path to `CGAL_ROOT/path/to/file`, in the init file, you should write 
```
SET(PATH_TO_FILE /cgal_root/path/to/file CACHE FILEPATH "")
```


Note that you only need to set `WITH_tests=ON`, and not `WITH_examples` and `WITH_demos`. In the case of a "release testsuite", setting more than `WITH_tests` will lead to cmake errors, and they are automatically added by the script in the case of a "branch testsuite".

Also note that if you want to use LEDA, you need this:
```
set(CGAL_DISABLE_GMP ON CACHE BOOL "")

set(WITH_LEDA ON CACHE BOOL "")
set(LEDA_INCLUDE_DIR /deps/include CACHE STRING "")
set(LEDA_LIBRARIES /deps/lib/libleda_numbers.so CACHE STING "")
```

#### CGAL-I
This is the symbolic link that leads to the last unzipped testsuite. It should be created automatically by the script when downloading the release, but if you use the option `-c` you should be careful that `CGAL-I` exists and points where you want it. 
It will not be used if the option `-g` is given to `autotest_cgal_with_ctest`

#### CGAL-git
This is the symbolic link that leads to the CGAL git branch you wish to test. Create it with the following command:
```
ln -s path/to/CGAL/branch CGAL_ROOT/CGAL-git
```
This is only used if the option `-g` is given to `autotest_cgal_with_ctest`.
**Note:** if there are build directories under `CGAL-git/PKG/[demo/test/example]/build`, CMake will fail to configure, because those build directories will be considered like a package and conflicts about naming will be detected.

#### The ssh directory
This directory is only used for remote testsuites. It should contain a copy of all the ssh keys you need to contact the host that will run the tests and the upload destination, the associated `known_hosts`, and a `config` file to configure which key should be used for which host.

**Trick**: to get the known host, yoou can modify the docker run call in `autotest_cgal_with_ctest` by adding -i and /bin/bash to access the configured docker container, connect by ssh to each of the mentionned hosts, and once all of them has been added to the known hosts, you can call
```
cp ~/.ssh/known_hosts /tmp_ssh
```
to get back the updated known hosts to your local machine.

#### RELEASE_NR and last_release_id
- `RELEASE_NR` contains the name of the last downloaded release archive. it is used internally. When `autotest_cgal_with_ctest` tries to download the last release, it will compare its name with RELEASE_NR. If they match, it will stop and say that this release has already been tested.
- `last_release_id` contains the same name without .tar.gz, and must exist to define some needed variables in the script. It is essentially here to be easily edited by a user that doesn't want to download the last release.

#### list_test_packages
This file looks like this:
```
echo PACKAGE_1
echo PACKAGE_2
echo PACKAGE_3
.
.
.
echo PACKAGE_4
```
with PACKAGE_n the name of a package that will be tested, like AABB_tree or Polyhedron.
If the file is present, only those packages will be tested.

#### autotest_cgal_with_ctest
This is the script that leads everything. Possible options are
- `-c`  : Use the latest unzipped release instead of getting a new one from the server
- `-l`  : Do not upload the results.
- `-n`  : Don't execute the tests, only compile.
- `-s`  : Show progress. Verbose mode.
- `-k`  : Keep the compiled results.
- `-g`  : Run from a git branch
