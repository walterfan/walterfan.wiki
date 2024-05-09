# HowTo
## How to get the Largest Folder in the Root Directory:

If you want to find the largest folder starting from the root directory (/), you can use the following command:
```
sudo du -a / | sort -n -r | head -n 1
```

* 显示当前目录下每个文件或目录的磁盘使用情况，并以人性化格式排序：
```
du -ah --max-depth=1 | sort -h
```

* 查找并显示当前目录下最大的10个文件的人性化大小：
```
du -a . --max-depth=1 | sort -h | head -n 10
``
## How to list folder/files sorted by their size

```
du -sh -- *  | sort -rh  # Files and directories, or
du -sh -- */ | sort -rh  # Directories only
```
## How to execute a command for multiple times

```
seq 5 | xargs -n 1 echo "hello world"
```
## How to monitor application calls

```

strace -c firefox

```

## How to generate core dump file

```
#ulimit -S -c 0
ulimit -c unlimited
ulimit -c
sudo sysctl -w kernel.core_pattern=/var/crash/core.%u.%e.%p
```


It is better to write a shell to enable it by default

```sh
function enable_core_dump(){
    echo pass|sudo -S whoami
    sudo mkdir -p /var/core
    sudo chmod 1777 /var/core
    core_pattern="/home/${USER}/var/crash/core.%u.%e.%p"
    
    if ! grep -q "ulimit -c unlimited" ~/.bashrc; then
        echo "ulimit -c unlimited" >> ~/.bashrc
        source ~/.bashrc
        echo "ulimit statement added to ~/.bashrc."
    fi

    if ! grep -q "kernel.core_pattern = ${core_pattern}" /etc/sysctl.d/10-custom.conf; then
        echo "kernel.core_pattern = ${core_pattern}" | sudo tee -a /etc/sysctl.d/10-custom.conf
        sudo sysctl -p
        echo "Core pattern configuration added to /etc/sysctl.d/10-custom.conf."
    fi
}

enable_core_dump
```

you can use the following command to generate a coredump file

```
kill -s SIGSEGV <PID>
```
such as

```
sleep 1 & kill -s SIGSEGV $!
```


# General Questions

## How to find process with top memory or cpu 

```

ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head
```

##  ERROR Can't get local hostipaddr

```
$ hostname
# output: wf001.fym.com
$ vi /etc/hosts 

# add 10.224.1.2 wf001.abc.com wf001
```

##  how to change hostname

*  1. hostname NEW_NAME_HERE

This will change the hostname until next reboot. The change won’t be visible immediately in your current terminal. Start a new terminal to see the new hostname.

*  2. To change the name permanently, run command to edit the host files:

```
vi /etc/hostname
vi /etc/hosts
```

*  In both files, change the name to what you want and save them

##  find the top 10 files as size

```
find . -name *.wav |sort -nr|head
```

## find if the file contains hello
```
find  . -name "*.py" -print -exec fgrep hello {} \;
```

## SSH or SCP without login

use case:
*  scp wave file from 10.224.57.120 to 10.224.57.220
```
1. On server 57.120
 1.  generate private key and public key to ~/.ssh/id_rsa.pub
ssh-keygen -t rsa

2. On server 57.220
copy id_rs.pub to 57.220

3. On 57.220
cat id_rsa.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh/authorized_keys
```

## What does > /dev/null 2>&1 mean?

There are three file descriptors (you can think of them as “data pipes”) are often called STDIN, STDOUT, and STDERR
The built-in numberings for them are 0, 1, and 2

## How to check library content
*  objdump -t *.a  | grep xxx
*  objdump -T *.so | grep xxx

## How to extract rpm package
*  rpm2cpio WBXds-1.0-1.i386.rpm | cpio -idmv

## How to add user to sudo list
```
$usermod -aG sudo username
```
*  or use visudo
```
<username> ALL=(ALL) ALL
```
## Enable root login over SSH

*  As root, edit the sshd_config file in /etc/ssh/sshd_config:

``` 
nano /etc/ssh/sshd_config 
```

*  Add a line in the Authentication section of the file that says PermitRootLogin yes. This line may already exist and be commented out with a "#". In this case, remove the "#".

```
Port 22
Protocol 2
LogLevel INFO
X11Forwarding no
MaxAuthTries 4
IgnoreRhosts yes
HostbasedAuthentication no
PermitRootLogin yes
PermitEmptyPasswords no
PermitUserEnvironment no
Ciphers aes128-ctr,aes192-ctr,aes256-ctr
ClientAliveInterval 600
Banner /etc/issue

# for sftp
Subsystem      sftp    internal-sftp

```

*  Save the updated /etc/ssh/sshd_config file.
*  Restart the SSH server:

``` 
service sshd restart 
```

## set development environment

1. smbpasswd -a walter

2. vi /etc/samba/smb.conf

```
[walter]
path=/home/walter
writeable=yes
browseable=yes
valid users=root
```

3. vi /etc/profile or .bash_rc

```
alias ll='ls -l'

alias cwhat='cd /cygdrive/d/workspace/cpp/cwhat'
alias gtd='cd /cygdrive/d/workspace/java/gtd'
alias push='git push origin master'
alias pull='git pull origin master'
```


## LINUX系统启动级别

查看/etc/inittab文件，其主要内容如下：

```

 1.  0 - halt (Do NOT set initdefault to this)
 1.  1 - Single user mode
 1.  2 - Multiuser, without NFS (The same as 3, if you do not have networking)
 1.  3 - Full multiuser mode
 1.  4 - unused
 1.  5 - X11
 1.  6 - reboot (Do NOT set initdefault to this)
 1.

id:5:initdefault:
... ...
```

*  0：停机(不要设置为启动默认级别)
*  1：单用户模式
*  2：多用户，无NFS(如果您没有配置网络，该级别与3一样)
*  3：完全多用户模式
*  4：不使用
*  5：X11图形模式
*  6：重启(不要设置为启动默认级别)

如果想让系统不用图形模式登陆可将id:5:initdefault: 中的5改为3即可。

## How to set Linux运行级别

Linux 启动时，运行一个叫做init 的程序，然后由它来启动后面的任务，包括多用户环境，网络等。
那么，到底什么是运行级别呢？简单的说，运行级就是操作系统当前正在运行的功能级别。这个级别从1 到6
，具有不同的功能。这些级别在/etc/inittab 文件里指定。这个文件是init
程序寻找的主要文件，最先运行的服务是那些放在/etc/rc.d 目录下的文件。
大多数的Linux 发行版本中，启动脚本放在/etc/rc.d/init.d，这些脚本被ln 命令来连接到 /etc/rc.d/rcn.d
目录(这里的n 就是运行级0-6)。如：/etc/rc.d/rc5.d 下面的S10network
就是连接到/etc/rc.d/init.d下的network 脚本的。因此，我们可以知道，rc5.d 下面的文件就是和运行级5 有关的。

## How to split and merge large file?

*  `$ split -b 100m filename`
*  `$ cat x* > largeflie?`

## how to sync up time

```
service ntpd stop
ntpdate 10.224.13.1
```

## how to add user

```
adduser walter
# if centos , replace sudo with root
usermod -aG sudo walter
walter/pass1234
```

## How to sudo without password

sudo visudo

Visudo is a tool used to edit the configuration file of sudo itself. The command will prompt your for your password. Enter it one last time. The configuration file will open in a text editor, most likely [nano](https://www.nano-editor.org/). Scroll down to the end of the document and add the following line:
```
username ALL=(ALL) NOPASSWD: ALL
```

# How to update/sync time

```
sudo ntpdate time.nist.gov
# or
sudo date -s "$(wget -qSO- --max-redirect=0 google.com 2>&1 | grep Date: | cut -d' ' -f5-8)Z"

```