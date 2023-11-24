# Kernel module tips
## list kernel modules

* list modules
```
lsmmod

```

* find module 
```
find /lib/modules/`uname -r`|grep v4l2loopback
```

## reference
* https://docs.kernel.org/admin-guide/index.html