# general
## try emq
1. start emqx docker
```
docker run -d --name emqx -p 1883:1883 -p 8083:8083 -p 8084:8084 -p 8883:8883 -p 18083:18083 emqx/emqx:latest
```

2. try emqx

Start your web browser and enter http://localhost:18083/ admin/public