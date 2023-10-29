# Installation

```
sudo docker run --detach \
  --hostname gitlab.walterfan.com \
  --publish 7003:443 --publish 7002:80 --publish 7022:22 \
  --name gitlab \
  --restart always \
  --volume $GITLAB_HOME/config:/etc/gitlab \
  --volume $GITLAB_HOME/logs:/var/log/gitlab \
  --volume $GITLAB_HOME/data:/var/opt/gitlab \
  --shm-size 256m \
  gitlab/gitlab-ce:latest
```