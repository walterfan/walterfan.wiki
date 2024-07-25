# Cross Compile

## Background

![compile](https://github.com/user-attachments/assets/a1809294-fcd5-4261-9fde-5bbc686f4f42)

![cross compile](https://github.com/user-attachments/assets/ff674e9d-975c-4861-b3a8-36d322136e35)

## Why

* Speed
Target platform usually designed to have low cost and low power consumption. So the speed of 
the CPU will be not good at compiling. 
* Capability
Target platform have less storage and less memory to sustain running a big project. 
* Availability
Not all the system for target platform has the resources to support compile natively. 
* Flexibility
A complete build environment need lots of the software to support.

## How

1. Download the [Bootlin toolchain binaries ](https://developer.nvidia.com/embedded/jetson-linux) from the NVIDIA Jetson Linux home page.
2. Uncompress tool chain as below

```
$ mkdir $HOME/l4t-gcc
$ cd $HOME/l4t-gcc
$ tar xf aarch64--glibc--stable-2020.08-1.tar.bz2
```

3. Copy or mount necessary header and libraries files

* copy headers and libraries
```
$scp -r /usr/include user@host:/home/user/cross_compile_deps/aarch64-linux-gnu/include
 
$scp -r /usr/lib/aarch64-linux-gnu user@host:/home/user/cross_compile_deps/aarch64-linux-gnu/lib
```

* or mount it from arm host to x86 host

  - arm host
```
$ sudo apt update
$ sudo apt install nfs-kernel-server
$ sudo vim /etc/exports
/ *(rw,sync,no_subtree_check, no_root_squash)
$ sudo exportfs -a 
$ sudo systemctl restart nfs-kernel-server.service
$ sudo exportfs
/ (world)
```
  
  - x86 host

```
$ sudo apt update
$ sudo apt install nfs-common
$ sudo mkdir –p /mnt/rootfs
$ sudo /etc/fstab
x.x.x.x:/ /mnt/rootfs nfs defaults 0 0
$ sudo mount –t nfs $arm_host:/ /mnt/rootfs
$ ls /mnt/rootfs/
```

4. Setting the CROSS_COMPILE Environment Variable 

```
$ export CROSS_COMPILE=$HOME/l4t-gcc/bin/aarch64-buildroot-linux-gnu-
$ export CROSS_COMPILE_FLAG=true
$ export CROSS_COMPILE_DEPS_PATH=$HOME/cross_compile_deps/aarch64-linux-gnu
$ export CROSS_COMPILE_TOOL_CHAIN=$HOME/l4t-gcc

```
5. change CMakeLists.txt

```
cmake_minimum_required(VERSION 3.10)
set(PROJECT_NAME waltertest)
project(${PROJECT_NAME})

if($ENV{CROSS_COMPILE_FLAG} MATCHES "true")
    # cross compile chain
    message("define cross compile chain when compiled in x86_64 platform.")
    set(CMAKE_C_COMPILER $ENV{CROSS_COMPILE}gcc)
    set(CMAKE_CXX_COMPILER $ENV{CROSS_COMPILE}g++)
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -Wl,-rpath-link,$ENV{CROSS_COMPILE_PATH}/lib:$ENV{CROSS_COMPILE_TOOL_CHAIN}/lib)")

     message("CROSS_COMPILE_DEPS_PATH=${CROSS_COMPILE_DEPS_PATH} ")
     include_directories(SYSTEM $ENV{CROSS_COMPILE_PATH}/include)
     # glib
     include_directories(SYSTEM $ENV{CROSS_COMPILE_PATH}/include/glib-2.0)
     include_directories(SYSTEM $ENV{CROSS_COMPILE_PATH}/include/glib-2.0/include)
     # lib path
     link_directories($ENV{CROSS_COMPILE_PATH}/lib)
     link_directories($ENV{CROSS_COMPILE_TOOL_CHAIN}/lib)
endif()

```

## Reference
* https://ftp.gnu.org/pub/old-gnu/Manuals/ld-2.9.1/html_node/ld_3.html
* [GCC FAQ Entry](https://gcc.gnu.org/faq.html#rpath)
* [libstdc++ Manual Entry](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dynamic_or_shared.html#manual.intro.using.linkage.dynamic)
* [ld man page](https://man7.org/linux/man-pages/man1/ld.1.html)
* [ld.so man page](https://man7.org/linux/man-pages/man8/ld.so.8.html)