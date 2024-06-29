# MAC FAQ

## How to connect remote host and enable xforward 
```
$> brew info xquartz
xquartz: 2.8.1 (auto_updates)
https://www.xquartz.org/
/usr/local/Caskroom/xquartz/2.8.1 (103.5MB)
...
Verify your .ssh_config:

$> cat ~/.ssh/config
Host *
    ForwardX11 yes
    ForwardX11Trusted yes
    ForwardAgent yes
Start your X11 app or service:

$> launchctl start org.xquartz.startx

$> launchctl list | grep -i quart
96701   -9  org.xquartz.startx

Export your X11 Server:

$> export DISPLAY=localhost:0.0
Connect to your remote host and test:

$> ssh -Y remote_host
Last login: Mon Apr 26 13:14:01 2021 from host
$> xclock
```

## cannot connect internet

system setting --> network --> add location: change other location to reset network setting if you use VPN or 梯子


## How to set brew mirror?

refer to https://mirrors.ustc.edu.cn/help/brew.git.html

## Got error when exeucte "xcrun --show-sdk-path"

It happens to me every time Xcode has new version. clang and bunch of other apps can't find old name SDK.
then i do something stupid:
```
cd /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/
sudo ln -s MacOSX.sdk <<PUT HERE ANY SDK NAME WANTS and MISSES>>
```
## xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance

This problem happens when xcode-select developer directory was pointing to /Library/Developer/CommandLineTools when a full regular Xcode was required (happens when CommandLineTools are installed after Xcode)

Solution:

* Install Xcode (get it from https://appstore.com/mac/apple/xcode) if you don't have it yet.
* Accept the Terms and Conditions.
* Ensure Xcode app is in the /Applications directory (NOT /Users/{user}/Applications).
* Point xcode-select to the Xcode app Developer directory using the following command:
* sudo xcode-select -s /Applications/Xcode.app/Contents/Developer

Note: Make sure your Xcode app path is correct.

* Xcode: /Applications/Xcode.app/Contents/Developer
* Xcode-beta: /Applications/Xcode-beta.app/Contents/Develope

## How to resolve wifi connection with excalmatory

```
cd /Library/Preferences/SystemConfiguration
sudo mv com.apple.airport.preferences.plist /tmp
sudo mv NetworkInterfaces.plist /tmp
sudo mv com.apple.wifi.message-tracer.plist /tmp
sudo mv preferences.plist /tmp
```

## Xcode

```
xcode-select --print-path
xcode-select --install
xcode-select -p
xcodebuild -runFirstLaunch

sudo xcode-select -switch /Library/Developer/CommandLineTools
```

## How to Disable Automatic Termination in Mac OS X
Launch Terminal and enter the following defaults write command:
```
defaults write -g NSDisableAutomaticTermination -bool yes
```
Relaunch apps that use auto-termination for changes to take effect.

* Re-Enable Automatic App Termination in Mac OS X

You can always reenable the default behavior of OS X and turn auto termination back on:
```
defaults delete NSDisableAutomaticTermination
```
Or by reversing “yes” to “no” and running the original command again:
```
defaults write -g NSDisableAutomaticTermination -bool no
```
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

# How to remove float icon that stuck on screen

Turns out, I just had to reset the 'dock' process. I opened Terminal and typed
```
killall Dock
```

and pressed enter. The screen flashed for a second, and everything came back with my stuck icon gone.

If that fails, the issue may be with Finder (this is the case with the similar issue of [Stacks](https://support.apple.com/en-us/HT209101) categories "burned in" to your desktop background). Running

```
killall Finder
```

will address that.