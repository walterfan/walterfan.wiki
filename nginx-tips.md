# nginx tips

## run nginx by docker
* command
```
sudo docker run -it --rm -d -p 80:80 --name web -v `pwd`:/usr/share/nginx/html -v ./site.conf:/etc/nginx/conf.d/default.conf nginx 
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


## nginx configuration example - static content

```

# Nginx configuration

server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name localhost;

    index index.html index.php;
    error_log  /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }

    location /package/ {
        root /workspace/package;
        autoindex on;
        allow all;
    }

    location ~ /\.ht {
        deny  all;
    }

}
```

## nginx configuration example - php/tomcat/python

```
# Nginx configuration

upstream tomcat_server_pool {
    server 127.0.0.1:1975 weight=1 max_fails=2 fail_timeout=30s;
}

upstream python_app_server {
    server 127.0.0.1:8000 weight=1 max_fails=2 fail_timeout=30s;
}

server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name localhost;

    index index.html index.php;
    error_log  /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    root /web/public;

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }


    location /wiki/
    {
        #proxy_next_upstream http_502 http_504 error timeout invalid_header;
        #proxy_redirect http://localhost/ http://localhost:1975/;
        proxy_pass http://tomcat_server_pool;
        proxy_set_header Host $host:$server_port;
        proxy_set_header X-Forwarded-For $remote_addr;

    }

    location /doc/ {
        root /workspace/walter/wfnote/site;
        autoindex on;
        allow 127.0.0.1;
        deny all;
    }


    location /site {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;

        if (!-f $request_filename) {
          proxy_pass http://python_app_server;
          break;
        }
      }


}


```

## nginx configuration with python/php

```
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
	
	index index.html index.php;
        error_log  /var/log/nginx/error.log;
        access_log /var/log/nginx/access.log;

	server_name fanyamin.com www.fanyamin.com; 

	root /var/www/html;


	location / {
		# First attempt to serve request as file, then
		# as directory, then fall back to displaying a 404.
		try_files $uri $uri/ =404;
	}

	location /tao {
            #include /etc/nginx/uwsgi_params;
            #uwsgi_pass pims;
	    
            proxy_pass http://127.0.0.1:9000/tao;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
	    
        }

	location ~ \.php$ {
	    include snippets/fastcgi-php.conf;
            fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
	}


	location ~ /\.ht {
		deny all;
	}

	location ~ ^/static/(.*) {
           alias /opt/static/$1;
        }

        location /favicon.ico {
           alias /opt/static/favicon.ico;
        }

	location /book {
           alias /opt/book;
           try_files $uri $uri/ =404;
           auth_basic "Restricted Content";
           auth_basic_user_file /etc/nginx/.htpasswd;
        }  


    listen [::]:443 ssl; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/www.example.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/www.example.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = www.example.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80 default_server;
    listen [::]:80 default_server;

    server_name example.com www.example.com;
    return 404; # managed by Certbot


}

```