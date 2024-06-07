# FAQ

## how to set mirror and cache of docker hub

> Ubuntu 16.04+、Debian 8+、CentOS 7+

创建或修改 `/etc/docker/daemon.json`：

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
    "registry-mirrors": [
        "https://dockerproxy.com",
        "https://docker.mirrors.ustc.edu.cn",
        "https://docker.nju.edu.cn"
    ]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```


## How to add tag for an existed image

```
docker tag <image_id> walter/gstdev:1.0
```
# Permission

## Q. Got permission denied while trying to connect to the Docker daemon socket
```
# ignore the groupadd command if you already has it
sudo groupadd docker
sudo usermod -aG docker $USER

```


## How to fix docker: Got permission denied while trying to connect to the Docker daemon socket

```
sudo groupadd docker
# Add your user to the docker group.
sudo usermod -aG docker ${USER}
# You would need to loog out and log back in so that your group membership is re-evaluated or type the following command:
su -s ${USER}
# Verify that you can run docker commands without sudo.
docker run hello-world
```