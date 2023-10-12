# Frequent Issues
## nvbufsurftransform: Could not get EGL display connection
* Make sure DISPLAY is not set. Unset if necessary.
```
export DISPLAY=:0
```
* Disable X11-forwarding.