# Nvidia Jetson Tips

## [What is Jetson?](https://developer.nvidia.com/embedded/faq#what-is-jetson)

NVIDIA® Jetson is the world's leading platform for [AI at the edge](https://www.nvidia.com/en-us/autonomous-machines/). It combines high-performance, low-power compute modules with the NVIDIA AI software stack. It’s the ideal platform for advanced robotics and other autonomous products.

For more information, see the NVIDIA Jetson [Developer Site](https://developer.nvidia.com/embedded). For product datasheets and other technical collateral, see the [Jetson Download Center](https://developer.nvidia.com/embedded/downloads).

## [What is JetPack?](https://developer.nvidia.com/embedded/faq#what-is-jetpack)

NVIDIA JetPack SDK provides the foundation for building AI applications on Jetson. It bundles all the Jetson platform software, including TensorRT, cuDNN, CUDA Toolkit, VPI, GStreamer, and OpenCV, all built on top of Jetson Linux (L4T) with LTS Linux kernel.

See [this link](https://developer.nvidia.com/embedded/develop/software) for information about JetPack and all the Jetson software.


## What is Vulkan?

Vulkan® is a low-level API that gives direct GPU access to developers who want the ultimate control. With a simpler, thinner driver, Vulkan has less latency and overhead than traditional OpenGL® or OpenGL® ES. Vulkan has efficient multithreading capabilities with multi-core CPUs that keep the graphics pipeline loaded, enabling a new level of performance on existing hardware.

Vulkan is the first new-generation graphics and compute API that is cross platform. This allows developers to create applications for a variety of PC and mobile devices and operating systems. Like OpenGL, Vulkan is an open, royalty-free standard for any platform to adopt. For developers who prefer to remain on OpenGL, NVIDIA continues to maintain and support OpenGL and OpenGL ES.

## how to check jetpack version
```
sudo apt-cache show nvidia-jetpack
```

## how to check serial number

```
cat /sys/firmware/devicetree/base/serial-number 
```

## how to check jetson board version
```
$ cat /etc/nv_tegra_releas
R35 (release), REVISION: 4.1, GCID: 33958178, BOARD: t186ref, EABI: aarch64, DATE: Tue Aug  1 19:57:35 UTC 2023

$ ./jetsonInfo.py
NVIDIA NVIDIA Orin NX Developer Kit
 L4T 35.4.1 [ JetPack UNKNOWN ]
   Ubuntu 20.04.6 LTS
   Kernel Version: 5.10.120-tegra
 CUDA 11.4.315
   CUDA Architecture: 8.7
 OpenCV version: 4.5.4
   OpenCV Cuda: NO
 CUDNN: 8.6.0.166
 TensorRT: 8.5.2.2
 Vision Works: NOT_INSTALLED
 VPI: 2.3.9
 Vulcan: 1.3.204
```

or 

查看NVIDIA Jetson板子的硬件版本号通常涉及以下几个步骤：

1. **查看Linux for Tegra (L4T) 版本**：可以使用以下命令来查看L4T的版本信息，这通常可以在`/etc/nv_tegra_release`文件中找到：
   ```
   head -n 1 /etc/nv_tegra_release
   ```
   这个命令会显示类似以下格式的信息：
   ```
   CopyR28 (release), REVISION: 2.1, GCID: 11272647, BOARD: t186ref, EABI: aarch64, DATE: Thu May 17 07:29:06 UTC 2018
   ```
   其中`R28`可能表示L4T的版本号。

2. **查看CUDA版本**：CUDA版本可以通过CUDA编译器的版本信息来查看：
   ```
   nvcc --version
   ```
   或者使用包管理器查询CUDA包的版本：
   ```
   dpkg -l | grep cuda
   ```

3. **查看cuDNN版本**：cuDNN版本可以通过查看`libcudnn8`包的版本来获取：
   ```
   dpkg -l libcudnn8
   ```

4. **查看OpenCV版本**：OpenCV版本可以通过包管理器查询`libopencv`包的版本来查看：
   ```
   dpkg -l libopencv
   ```

5. **查看TensorRT版本**：TensorRT版本可以通过查询`tensorrt`包的版本来获取：
   ```
   dpkg -l tensorrt
   ```

6. **使用jetson-stats工具**：`jetson-stats`是一个资源管理器，可以用来查看Jetson板子的硬件和软件状态信息。安装后，可以通过以下命令启动：
   ```
   sudo jtop
   ```
   在`jtop`界面中，按数字6可以查看包括JetPack在内的多个软件版本的信息。

7. **查看系统信息**：可以通过查看`/etc/lsb-release`文件来获取操作系统版本信息：
   ```
   cat /etc/lsb-release
   ```
   此外，`uname -a`命令可以显示包括内核版本在内的系统信息。



## how to compile program on x86 server and run the program on jetson that use arm architect?

refer to https://docs.nvidia.com/jetson/l4t-multimedia/cross_platform_support.html

To compile a program on an x86 server and run it on an NVIDIA Jetson device that uses the ARM architecture, you can follow these steps:

1. **Set Up Cross-Compilation Toolchain:**

   Install the necessary cross-compilation tools on your x86 server. For example, you can use `aarch64-linux-gnu` toolchain for 64-bit ARM.

   On Ubuntu, you can install the toolchain with:

   ```sh
   sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
   ```

2. **Set Up the Cross-Compilation Environment:**

   Download the appropriate NVIDIA Jetson cross-compilation tools and libraries from the [NVIDIA Jetson Download Center](https://developer.nvidia.com/embedded/downloads).

3. **Create a Toolchain File (Optional):**

   If you are using CMake, you can create a toolchain file to simplify the cross-compilation process. Create a file named `aarch64-toolchain.cmake` with the following content:

   ```cmake
   SET(CMAKE_SYSTEM_NAME Linux)
   SET(CMAKE_SYSTEM_PROCESSOR aarch64)

   SET(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
   SET(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)

   SET(CMAKE_FIND_ROOT_PATH /path/to/jetson/rootfs)
   SET(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
   SET(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
   SET(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
   ```

4. **Cross-Compile the Program:**

   If you are using a Makefile, you can cross-compile your program with:

   ```sh
   make CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++
   ```

   If you are using CMake, you can cross-compile your program with:

   ```sh
   mkdir build
   cd build
   cmake -DCMAKE_TOOLCHAIN_FILE=../aarch64-toolchain.cmake ..
   make
   ```

5. **Transfer the Compiled Program to the Jetson Device:**

   Use `scp` or `rsync` to transfer the compiled binary to the Jetson device:

   ```sh
   scp path/to/your/program user@jetson-ip:/path/on/jetson/
   ```

   For example:

   ```sh
   scp myprogram aarch64@192.168.1.100:/home/aarch64/
   ```

6. **Run the Program on the Jetson Device:**

   SSH into the Jetson device and run the program:

   ```sh
   ssh user@jetson-ip
   ./path/on/jetson/myprogram
   ```

### Example Workflow

Let's say you have a simple `hello.c` program:

```c
#include <stdio.h>

int main() {
    printf("Hello, Jetson!\n");
    return 0;
}
```

Here's how you would cross-compile and run it on a Jetson device:

1. **Install the Cross-Compiler:**

   ```sh
   sudo apt-get install gcc-aarch64-linux-gnu
   ```

2. **Compile the Program:**

   ```sh
   aarch64-linux-gnu-gcc -o hello hello.c
   ```

3. **Transfer the Compiled Program:**

   ```sh
   scp hello user@jetson-ip:/home/user/
   ```

4. **Run the Program on Jetson:**

   ```sh
   ssh user@jetson-ip
   ./hello
   ```

This should display `Hello, Jetson!` on your Jetson device.

## Reference
* https://docs.nvidia.com/jetson/archives/r34.1/DeveloperGuide/index.html