# Overview

## Protocol
* RTMP
* HLS
* HDS
* DASH
* LLHLS

## Repo

https://github.com/ossrs/srs

## Build
* install dependencies

```shell
$ sudo apt-get install python python-dev
$ sudo apt-get install net-tools
$ sudo apt-get install -y cmake
$ sudo apt-get install build-essential
```
## installation

```shell

$ git clone https://github.com/ossrs/srs.git && cd srs/trunk
$ ./configure && make
```

# FAQ
## WebRTC push and pull media stream

```
export CANDIDATE="192.168.0.109"
docker run --rm --env CANDIDATE=$CANDIDATE \
  -p 1935:1935 -p 8080:8080 -p 1985:1985 -p 8000:8000/udp \
  registry.cn-hangzhou.aliyuncs.com/ossrs/srs:5 \
  objs/srs -c conf/rtc.conf
```

# Reference
* SRS 启动流程
https://blog.csdn.net/adkada1/article/details/120587589


* 音视频开发之SRS源代码知识点总结
https://blog.csdn.net/a410974689/article/details/116664525


* SRS4.0源代码分析
https://blog.csdn.net/adkada1/category_11392157.html

* SRS4.0源代码分析之总体介绍
https://blog.csdn.net/adkada1/article/details/120583331

* SRS开源直播服务 - StateThreads微线程框架学习
https://cloud.tencent.com/developer/article/1197338


* SRS4.0源代码分析之总体介绍
https://blog.csdn.net/adkada1/article/details/120583331

* SRS4.0源代码分析之WebRTC服务总体介绍
https://blog.csdn.net/adkada1/article/details/120590921

