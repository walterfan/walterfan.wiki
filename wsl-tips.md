# General
## How to move wsl to another driver

```
mkdir wsl
icacls D:\wsl /grant "walter:(OI)(CI)(F)"

cd wsl
mkdir Ubuntu-20.04
wsl --export Ubuntu-20.04 .\Ubuntu-20.04\ext4.vhdx --vhd
wsl --unregister Ubuntu-20.04
wsl --import-in-place Ubuntu-20.04 .\Ubuntu-20.04\ext4.vhdx

```

refer to https://blog.iany.me/2020/06/move-wsl-to-another-drive/

# Reference
* https://learn.microsoft.com/en-us/windows/wsl/basic-commands