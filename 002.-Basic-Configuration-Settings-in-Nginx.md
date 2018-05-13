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
Location blocks can be used to match requests to specific http behaviors. Here is a regular expression example :

```
events {
	
}

http {
	include mime.types;

	server {
		listen 80;
		server_name localhost;
		root /nginx_files/site/bootstrap/;

		location /greet {
			return 200 'Hello from Nginx !!!';
		}
	}
}
```
So the matching order is as follows:
1. = Exact Match
2. ^~ Preferential Prefix (Same as a standard match, but more important then regex)
3. ~&~* Regex Match
4. no modifier Prefix Match no modifier

For serving a folder inside a directory other then the root directory you can make a configuration file like this :

```
events {

}

http {
        include mime.types;

        server {
                listen 80;
                server_name localhost;
                root /nginx_files/site/bootstrap/;

                location /downloads {
                        root /nginx_files/site;
                        try_files $uri =404;
                }
        }
}
```