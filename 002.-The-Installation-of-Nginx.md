Nginx at its core is a reverse proxy. One of the main differences between Apache and Nginx is Nginx interprets incoming requests as URI locations whereas Apache prefers to interpret requests as file system locations.

Nginx is designed to solve the C10k problem.
http://www.wiki-zero.net/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvQzEwa19wcm9ibGVt

For installing nginx in an Ubuntu environment you can use 
```bash
$ apt-get install nginx
```
For installing nginx in a CentOs environment first you need to install Epel repository. After that, you can install the nginx. By default, nginx service is not started in a CentOs environment
```
$ yum install epel-release
$ yum install nginx
$ service nginx start
```

The configuration file exists in the following location: `$ ls -l /etc/nginx`

For checking Ubuntu version: `$ cat /etc/lsb-relase`

For building Nginx from source and for adding modules you can use:
```
$ apt-get update
$ apt-get install build-essential
$ wget http://nginx.org/download/nginx-1.11.3.tar.gz
$ tar -zxvf 
$ cd <nginx-director>
$ apt-get install libpcre3 libpcre3-dev libpcrecpp0v5 libssl-dev zlib1g-dev
$ ./configure --sbin-path=/usr/bin/nginx --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --with-debug --with-pcre --with-http_ssl_module
$ make
$ make install
$ nginx
```

For adding Nginx as a service:
```
$ git clone https://github.com/Fleshgrinder/nginx-sysvinit-script.git
$ cd nginx-sysvinit-script
$ make
# make uninstall
```

Updating Nginx is easy. Just download the new package. Configure it like above. Make and install it. After that:
`$ service nginx reload`