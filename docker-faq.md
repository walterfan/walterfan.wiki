# FAQ

## how to download docker image, export and import it

```
docker pull --platform linux/amd64  gcr.io/k8s-minikube/kicbase:v0.0.45
# export 
docker save -o kicbase.v0.0.45.tar gcr.io/k8s-minikube/kicbase:v0.0.45
gzip kicbase.v0.0.45.tar
# import
docker load -i kicbase.v0.0.45.tar.gz

```

## how to set mirror and cache of docker hub
```
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
    "registry-mirrors": [
        "https://do.nark.eu.org",
        "https://dc.j8.work",
        "https://docker.m.daocloud.io",
        "https://dockerproxy.com",
        "https://docker.mirrors.ustc.edu.cn",
        "https://docker.nju.edu.cn"
    ]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

or

> Ubuntu 16.04+、Debian 8+、CentOS 7+
```sh
$sudo vi /etc/docker/daemon.json
{
    "registry-mirrors": [
        "https://docker.m.daocloud.io/",
        "https://docker.nju.edu.cn/",
        "https://mirror.baidubce.com/"
  ]

}
$sudo systemctl daemon-reload
$sudo systemctl restart docker
```

## How to run docker with non-root user

https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user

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