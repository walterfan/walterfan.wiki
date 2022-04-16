


## Check listent port
*  lsof -iTCP -sTCP:LISTEN -P -n|grep 1099


## Question: wifi - Wi-Fi disconnects when I lock the mac

*  Solution:

```
 1.  ifconfig
 2.  cd /System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources
 3.  sudo ./airport en0 prefs DisconnectOnLogout=NO
```


## cannot load library as following

```
./unittest
dyld: Library not loaded: libboost_system.dylib
  Referenced from: /Users/walter/Documents/workspace/cpp/snippets/cpp/./unittest
  Reason: image not found
/bin/sh: line 1:  2486 Trace/BPT trap: 5       (core dumped) ./unittest
```

*  You can use the otool command with the -L option for the executable, which will display where the executable is expecting those libraries to be.
*  If the path to those need changing, use the install_name_tool command, which allows you to set the path to the libraries.
