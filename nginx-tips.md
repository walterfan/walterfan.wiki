# nginx tips

## run nginx by docker
* command
```
sudo docker run -it --rm -d -p 80:80 --name web -v ~/vsftp:/usr/share/nginx/html nginx 
```

* index.html
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Docker Nginx</title>
</head>
<body>
  <h2>Hello from Nginx container</h2>
</body>
</html>
```