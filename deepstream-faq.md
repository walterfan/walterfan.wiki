# Frequent Issues
## How to install deepstream sdk

refer to https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Quickstart.htm

Using the DeepStream tar package: https://catalog.ngc.nvidia.com/orgs/nvidia/resources/deepstream

Download the DeepStream 6.4 Jetson tar package deepstream_sdk_v6.4.0_jetson.tbz2 to the Jetson device.

Enter the following commands to extract and install the DeepStream SDK:

```sh
$  sudo tar -xvf deepstream_sdk_v6.4.0_jetson.tbz2 -C /
$ cd /opt/nvidia/deepstream/deepstream-6.4
$ sudo ./install.sh
$ sudo ldconfig

```

## nvbufsurftransform: Could not get EGL display connection
* Make sure DISPLAY is not set. Unset if necessary.
```
export DISPLAY=:0
```
* Disable X11-forwarding.