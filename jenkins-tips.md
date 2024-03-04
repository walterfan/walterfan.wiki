# 安装

1. 通过安装包的方式(apt 安装jenkins),直接在机器上安装jenkins的二进制文件.
```sh
$ wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
$ sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
$ sudo apt-get update
$ sudo apt-get install jenkins
```

安装这个软件包将会：
* 将Jenkins设置为启动时启动的守护进程。查看`/etc/init.d/jenkins`获取更多细节
* 创建一个'jenkins'用户来运行此服务
* 直接将控制台日志输出到文件`/var/log/jenkins/jenkins.log`。如果您正在解决Jenkins问题，请检查此文件
* /etc/default/jenkins`为启动填充配置参数，例如JENKINS_HOME
* 将Jenkins设置为在端口8080上进行监听。使用浏览器访问此端口以开始配置，侦听端口可通过编辑 /etc/default/jenkins 中的 HTTP_PORT 进行更改

参考 https://www.jenkins.io/zh/doc/book/installing/, 这是jenkin的官方网站的安装指导页.

# 配置

## 配置 jenkins的工作目录

jenkins的默认工作目录为/var/lib/jenkins/workspace, 这个目录下会有各种权限问题,所以安装后直接对jenkins的工作目录进行了配置,主要过程如下:

1. 修改jenkins的配置文件 /etc/default/jenkins, 
更改 JENKINS_HOME=/var/lib/jenkins为JENKINS_HOME=/home/$NAME
更改JENKINS_USER="root", 解决后续集成时的各种权限问题

2. 将jenkins工作目录更改为/home/jenkins
```
sudo mkdir /home/jenkins
sudo chown jenkins:jenkins /home/jenkins/
sudo cp /var/lib/jenkins/* /home/jenkins/ -rf
sudo chown -R root:root /home/jenkins, 对/home/jenkins目录执行-R选项,解决权限问题.
sudo /etc/init.d/jenkins restart, 重启jenkins(或者 systemctl 或者service对jenkins进行重启)
```

3. jenkins重启成功后,我们就可以通过浏览器来访问此次部署的jenkins了.
http://<host>:8080

4. jenkins日志路径 /var/log/jenkins/jenkins.log

