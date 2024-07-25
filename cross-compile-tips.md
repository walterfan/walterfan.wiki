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
2. uncompress tool chain as below

```
$ mkdir $HOME/l4t-gcc
$ cd $HOME/l4t-gcc
$ tar xf aarch64--glibc--stable-2020.08-1.tar.bz2
```

### Setting the CROSS_COMPILE Environment Variable 

```
$ export CROSS_COMPILE=$HOME/l4t-gcc/bin/aarch64-buildroot-linux-gnu-
```

## Reference
* https://ftp.gnu.org/pub/old-gnu/Manuals/ld-2.9.1/html_node/ld_3.html