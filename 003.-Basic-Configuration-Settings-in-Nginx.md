There are two different configuration terms for nginx :
1. Context The main parts of the nginx configuration file
2. Directive The subparts of the nginx configuration file

For sharing data between the nginx container and your windows host you can use the following :
```
$ docker run -d -p 80:80 -v d:/nginx_files:/nginx_files cgonul/nginx:ubuntu16.04LTS
```

A simple configuration for serving a static content is as follows /etc/nginx/nginx.conf:
```
events {
	
}

http {
	include mime.types;

	server {
		listen 80;
		server_name localhost;
		root /nginx_files/site/bootstrap/;
	}
}
```

