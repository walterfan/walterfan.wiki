# General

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