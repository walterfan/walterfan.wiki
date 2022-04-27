




# shortcuts

* match bracket: shift + cmd/ctrl + p 
* add bookmark: ctrl + shift + b (Preferences > General > Keys -> bind key)

# FAQ
## How to increate eclipse memory to avoid OOM

Go to your Eclipse setup folder
If you are running Eclipse on Mac OS X then Right click on eclipse.app icon
Click on Show Package Contents

Open eclipse.ini file
Change below parameters
```
-Xms512m
-Xmx3000m (Hoping your developer box has >4GB of memory)
```
Add below parameters
```
-XX:PermSize=256m
-XX:MaxPermSize=512m
```