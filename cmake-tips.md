# 常用指令
1. aux_source_directory：添加源代码文件夹
2. include_directories：包含头文件目录
3. link_directories：包含库文件目录
4. target_link_libraries：链接具体库文件
5. add_executable：使用指定的源文件来生成目标可执行文件
6. find_package：获取整个依赖包的头文件包含路径、库路径、库名字、版本号等
7. pkg_search_module：第三方库，功能类似 find_package


# judge platform

```
if (APPLE)
  message("it is macos")
elseif(WIN32)
  message("it is win32")
elseif(UNIX)
  message("it is unix")
endif()

```

# upgrade cmake to latest version

refer to https://askubuntu.com/questions/355565/how-do-i-install-the-latest-version-of-cmake-from-the-command-line

## A-1. Uninstall the default version provided by Ubuntu's package manager and configuration by using:
```
sudo apt remove --purge --auto-remove cmake
or:

sudo apt purge --auto-remove cmake
```

## A-2. Prepare for installation
```
sudo apt update && \
sudo apt install -y software-properties-common lsb-release && \
sudo apt clean all
```

## A-3. Obtain a copy of kitware's signing key.
```
wget -O - https://apt.kitware.com/keys/kitware-archive-latest.asc 2>/dev/null | gpg --dearmor - | sudo tee /etc/apt/trusted.gpg.d/kitware.gpg >/dev/null
```

## A-4. Add kitware's repository to your sources list for Ubuntu Focal Fossa (20.04), Ubuntu Bionic Beaver (18.04) and Ubuntu Xenial Xerus (16.04).

```
sudo apt-add-repository "deb https://apt.kitware.com/ubuntu/ $(lsb_release -cs) main"
```

## A-5. As an optional step, is recommended that we also install the kitware-archive-keyring package to ensure that Kitware's keyring stays up to date as they rotate their keys.

```
sudo apt update
sudo apt install kitware-archive-keyring
sudo rm /etc/apt/trusted.gpg.d/kitware.gpg
```

A-5.Note If running sudo apt update gets the following error:

```
Err:7 https://apt.kitware.com/ubuntu bionic InRelease
```

The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 6AF7F09730B3F0A4
Fetched 11.0 kB in 1s (7552 B/s)
Copy the public key 6AF7F09730B3F0A4 and run this command:
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 6AF7F09730B3F0A4
```

## A-6. Finally we can update and install the cmake package.
```
sudo apt update
sudo apt install cmake
```