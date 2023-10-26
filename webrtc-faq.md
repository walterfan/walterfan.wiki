# FAQ

## Checkout depot tools through proxy
```
mkdir depot_tools

git init
git config --global http.proxy '127.0.0.1:1087'
git remote add origin https://chromium.googlesource.com/chromium/tools/depot_tools.git

git pull origin main
```

## ## Checkout webrtc source through proxy
```
mkdir -p webrtc-checkout/src
cd webrtc-checkout/src
git init
git config --global http.proxy '127.0.0.1:1087'
git remote add origin https://chromium.googlesource.com/chromium/src.git 
git pull origin main
```
You may see error: RPC failed; curl 18 HTTP/2 stream 5 was not closed cleanly before end of the underlying stream
fatal: expected 'packfile' on MacOS

the solution is 
```
 git config --global http.version HTTP/1.1
```
## WebRTC CPU usage

refer to 

* https://webrtchacks.com/optimizing-webrtc-power-consumption-markus-handell/
* https://www.agora.io/en/blog/large-webrtc-video-grids-managing-cpu-and-network-constraints/
* https://www.techtarget.com/searchunifiedcommunications/feature/Large-group-WebRTC-meetings-require-managing-CPU-usage

## What protocols we need to know for WebRTC tech?

see [WebRTC 相关标准和协议一览](https://www.jianshu.com/p/63c90eae2487)

## What's the purpose of webrtc.gni

This is configuration file of GN, such as the following flag can control if enable bwe test logging

```
rtc_enable_bwe_test_logging = true
```

## What's the purpose of BUILD.gn

This is the root build file for GN. GN will start processing by loading this file, and recursively load all dependencies until all dependencies are either resolved or known not to exist (which will cause the build to fail). 

So if you add a new build file, there must be some path of dependencies from this file to your new one or GN won't know about it.

# What's the purpose of build/config/compiler/BUILD.gn

This is configuration of compiler flags, such as C/C++ flags

```
cflags_cc += [ "-std=${standard_prefix}++17" ]
cflags += [ "-fdebug-compilation-dir=." ]
#-Wno-psabi
#"-Wno-unused-but-set-parameter",
#"-Wno-unused-but-set-variable",
#cflags += [ "-Wmax-tokens" ]
#"-fuse-ctor-homing",
```