# Module manage
```
# list module
$ lsmod
# restart module v4l2loopback
$ rmmod v4l2loopback
$ modprobe v4l2loopback video_nr=12 card_label="Virtual Camera"  exclusive_caps=1

```

# Package manage
## How to update mirror

refer to 
* https://mirrors.ustc.edu.cn/help/ubuntu-ports.html#id5
* https://gist.github.com/walterfan/ff11c6a4dbedda23e73c729c8ac88d64