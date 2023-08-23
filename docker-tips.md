# Overview

docker 的命令很多, 可以用 docker help command 来获取详细帮助

| 操作	| 用法	| 例子	| 解释 |
|---|---|---|---|
| 拉取 docker 镜像 | docker pull [options] image_name[:tag] | docker pull ubuntu:latest	 | |
| 运行docker 实例 | docker run [options] image_name [command] [args...] | docker run -i -t --name mydocker ubuntu:latest /bin/bash | -i 使用交互模式,保持输入流打开 <br/> -t 分配一个伪终端\n--name 为运行的容器指定一个名字<br/>-c 为容器所分配的cpu<br/>-m 为容器所分配的 memory<br/>-v [host_dir]:[container_dir] 挂载本地目录到容器中<br/>-p [host_port]:[container_port] 映射本地端口到容器中的端口 |
| 获取 docker 镜像 | docker images [options] image_name | docker images	 | |
| Docker 实例更名 | docker rename <old_container_name> <new_container_name> | docker rename tomcat tomcat7 | |	
| Docker 中命令的执行 | docker exec [OPTIONS] CONTAINER COMMAND [ARG...]	docker exec -it tomcat /bin/bash | |	
| 拷贝文件到 Docker 中 | docker cp [OPTIONS] SRC_PATH CONTAINER:DEST_PATH | docker cp ./examples/guestbook/target/guestbook.war tomcat:/usr/local/tomcat/webapps | |

# Docker commands

*  列出 image

```
docker image
```  

* 拉取 image

```
docker pull ubuntu:jammy
```

* 启动 image (pull if it does not exist in local)

```
docker run --rm -it ubuntu:jammy /bin/bash
```

* 查找image

```
docker search jenkins
```

* 创建 image

```
docker commit <container_id> <new_image_name>
```

* 删除 image

```
docker rmi <image_name>
```

* 删除所有的退出的容器

```
docker container prune -f
sudo docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs sudo docker rm
```

* 删除不在用的 docker images

```
docker image prune -a
docker system prune -a
```


# Docker command example

```
docker run -d -p 8080:8080 plantuml/plantuml-server:tomcat
```

# 用 Dockerfile 构建image

## example 1

* create project folder 

```
	mkdir guestbook
	cd guestbook
	touch Dockerfile
```
	 
* Create Dockerfile 创建 Dockerfile
	
```	
FROM centos:6.7
MAINTAINER Walter Fan "walter.fan@gmail.com"	
RUN yum update
RUN yum install -y nginx
RUN echo "<html><body>Hello World</body></html>" > /usr/share/nginx/html/index.html
EXPOSE 80
```
	
* Build dockerfile 根据 Dockerfile 来创建镜像

```
docker build -t="walterfan/hfkb:v1" .
```

## example 2

```
FROM ubuntu:jammy
#RUN mv /etc/apt/sources.list /etc/apt/sources.list.orig
#COPY etc/apt/sources.list /etc/apt/sources.list

RUN apt-get -qq update && apt-get -qq upgrade && apt-get install -y \
    apt-utils \
    net-tools \
    build-essential \
    git \
    pkg-config \
    gcc \
    g++ \
    m4 \
    libtool \
    automake \
    libgcrypt20-dev \
    libssl-dev \
    autoconf \
    gnulib \
    wget \
    doxygen \
    libdbus-1-dev \
    libglib2.0-dev \
    clang \
    clang-tools \
    pandoc \
    lcov \
    libcurl4-openssl-dev \
    dbus-x11 \
    vim-common \
    libsqlite3-dev \
    iptables \
    curl \
    net-tools \
    tcpdump \
    gdb \
    locales \
    libbsd0 \
    vim \
    iproute2 \
    linux-tools-generic \
    linux-tools-common \
    rsyslog \
    less \
    ca-certificates \
    dumb-init


RUN locale-gen en_US en_US.UTF-8
COPY etc /etc
COPY opt /opt

WORKDIR /opt/rtc


```
