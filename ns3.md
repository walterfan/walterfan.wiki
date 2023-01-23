# Overview

It is Discrete event network simulator

* Model of the evolution of a networked system through discrete events in time
* Used for experimentation and education

![Image](https://user-images.githubusercontent.com/260126/213955728-060742d7-b3aa-4dbb-98fc-8b72fe346935.png)

1. openssl
refer to https://wiki.openssl.org/index.php/Compilation_and_Installation#OS_X
```
./Configure darwin64-x86_64-cc shared enable-ec_nistp_64_gcc_128 no-ssl2 no-ssl3 no-comp --openssldir=/usr/local/ssl/macos-x86_64
make depend
sudo make install
```

2. libevent
```
wget https://github.com/libevent/libevent/releases/download/release-2.1.12-stable/libevent-2.1.12-stable.tar.gz
tar xvfz
libevent-2.1.12-stable.tar.gz
./configure
make
make install
```

3. set environment
