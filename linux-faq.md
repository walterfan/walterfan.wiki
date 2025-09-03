# HowTo
## How to limit the file size of syslog?

在Ubuntu系统中，限制syslog文件大小可以通过修改rsyslog的配置文件来实现。以下是具体的步骤和方法：

1. **临时清除LOG文件**：如果你需要立即释放磁盘空间，可以通过重定向操作来清空`/var/log/syslog`文件。例如，使用以下命令：
   ```
   sudo su; > /var/sys/kern.log
   ```
   这将会清空`/var/log/syslog`文件，但请注意，这将丢失所有现有的日志数据。

2. **修改LOG配置文件**：要限制`/var/log/syslog`文件的大小，需要编辑`/etc/rsyslog.d/50-default.conf`文件，并设置固定的日志文件大小。你可以添加或修改配置，例如：
   ```
   .*;auth,authpriv.none       -/var/log/syslog
   ```
   并添加一个`$outchannel`指令来定义输出通道的名称、文件名、最大大小和达到最大大小时执行的命令。例如：
   ```
   $outchannel mysyslog,/var/log/syslog,1048576
   *.*;auth,authpriv.none  :omfile:$mysyslog
   ```
   这里`1048576`表示1MB的大小限制。如果文件达到这个大小，rsyslogd将执行`action-on-max-size`命令，然后重新打开文件并重试。

3. **使用logrotate进行日志轮转**：logrotate是一个系统守护进程，用于管理日志文件的轮转。你可以编辑`/etc/logrotate.d/rsyslog`配置文件，添加`size`指令来限制轮转文件的大小，例如：
   ```
   /var/log/syslog {
       rotate 7
       size 100k
       daily
       missingok
       notifempty
       delaycompress
       compress
       postrotate
           /usr/lib/rsyslog/rsyslog-rotate
   endscript
   ```
   这将限制轮转后的日志文件大小不超过100kB，并每天进行一次轮转。

4. **重启rsyslog服务**：修改配置后，需要重启rsyslog服务以使更改生效：
   ```
   sudo systemctl restart rsyslog.service
   ```
   或者使用：
   ```
   sudo service rsyslog restart
   ```
   然后，你可以通过以下命令检查rsyslog服务的状态：
   ```
   systemctl status rsyslog.service
   ```

通过上述步骤，你可以有效地限制Ubuntu系统中syslog文件的大小，防止日志文件无限制增长占用过多磁盘空间。

## how to set mirror 
* ubuntu
```
sudo sed -i 's@//.*archive.ubuntu.com@//mirrors.ustc.edu.cn@g' /etc/apt/sources.list
```

* debian

```
sed -i 's/deb.debian.org/mirrors.ustc.edu.cn/g' /etc/apt/sources.list.d/debian.sources
```

## How to get the Largest file/folder in the Root Directory:

To list files in a directory sorted by size on Ubuntu, you can use the `ls` command along with some additional options and pipes to other commands for sorting. Here are a few methods:

**Method 1: Using `ls` with `-l` and `-s` options**

```sh
ls -lSr
```

- `-l`: Use the long listing format.
- `-S`: Sort by file size.
- `-r`: Reverse the order (largest last).

**Method 2: Using `du` and `sort`**

First, use `du` to get the disk usage of files and then sort the output:

```sh
du -a | sort -n -r | head -n 10
```

- `-a`: Show file sizes in addition to directory sizes.
- `sort -n -r`: Sort numerically and reverse the order to show the largest files at the top.
- `head -n 10`: Show only the top 10 largest files.

**Method 3: Using `find` and `du`**

You can also use `find` to list files and pipe the output to `du`:

```sh
find . -type f -exec du -ch {} + | sort -hr | head -n 10
```

- `find . -type f`: Find all files in the current directory and subdirectories.
- `-exec du -ch {} +`: Execute `du` on each file to get human-readable sizes and total sizes for each directory.
- `sort -hr`: Sort by size in human-readable format (`-h`) and reverse the order (`-r`).
- `head -n 10`: Limit the output to the top 10 largest files.

Remember to replace `.` with the path to the directory you want to list files from if you're not in the directory you're interested in.

**Note**: The `du` command may take some time to execute if you have a large number of files or very deep directory structures.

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
```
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
useradd -m walter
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

## 路由表以及 ip route show 的输出

`ip route show`命令在Linux系统中用于显示当前的路由表。路由表是操作系统用来决定如何将网络流量从一个网络接口转发到另一个网络接口的规则集合。这个命令的输出可以提供关于你的网络配置和连接的详细信息。

输出通常包含以下几个部分：

1. **目的网络（Destination）**：这是IP地址或网络的范围，表示数据包要发送到的目标。

2. **网关（Gateway）**：当目的网络不在本地网络上时，数据包将被发送到这个IP地址。如果数据包是发送到本地网络的，网关通常是目的IP地址本身。

3. **子网掩码（Genmask）**：与目的网络地址一起使用，以确定路由表中的条目是否与特定的IP地址匹配。

4. **Flags**：表示路由条目的一些属性，常见的标志有：
   - `U`：路由是活动的（up）。
   - `G`：使用网关。
   - `H`：目的地址是一个单独的主机。
   - `D`：路由是动态创建的。
   - `M`：路由表项已被修改。
   - `!`：表示路由不可达。

5. **Metric**：是一个数值，用来指示使用该路由的成本或优先级。数值越小，优先级越高。

6. **MTU**（最大传输单元）：这是通过该路由可以传输的最大数据包大小。

7. **Iface**：表示数据包将通过的网络接口名称，如`eth0`、`wlan0`等。

8. **Protocol**：指定路由是如何添加到路由表的，如`kernel`、`static`、`boot`等。

9. **Scope**：表示路由的作用范围，常见的有：
   - `link`：仅在同一网络接口上有效。
   - `host`：用于到达单个主机。
   - `global`：用于到达远程网络。

10. **Type**：描述路由的类型，如`unicast`（单播）、`local`（本地）、`broadcast`（广播）或`multicast`（多播）。

11. **Protocol code**：表示路由协议的缩写，如`R`（路由信息协议）、`S`（静态路由）等。

一个典型的`ip route show`命令的输出示例可能如下：

```
default via 192.168.1.1 dev eth0 proto static
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

这里显示了两条路由规则：
- 第一条表示所有未明确列出的目标网络（`default`）都将通过网关`192.168.1.1`在网络接口`eth0`上进行路由。
- 第二条表示对于`192.168.1.0/24`这个子网的路由，数据包将直接在`eth0`接口上发送，源地址是`192.168.1.10`。

理解路由表对于诊断网络问题和优化网络性能非常重要。