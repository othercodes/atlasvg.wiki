## Install AtlasVG pre-requisites

Follow installation instructions from README

## Install web server

`apt-get install nginx php-fpm`

## Configure vhost

### Copy default configuration

`cp /etc/nginx/sites-available/default /etc/nginx/sites-available/example.com`

## modify server directive in the copied file

```
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;

        include snippets/snakeoil.conf;

        root $SRC_LOCATION/public;

        index index.html index.htm index.php;
        
        server_name EXAMPLE.COM;

        location / {
                try_files $uri $uri/ /index.php?$query_string;
        }

        location = /favicon.ico { access_log off; log_not_found off; }
        location = /robots.txt  { access_log off; log_not_found off; }

        error_page 404 /index.php;

        location ~ \.php$ {
                fastcgi_pass unix:/var/run/php/php7.3-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
                include fastcgi_params;
        }

        location ~ /\.(?!well-known).* {
                deny all;
        }
}
```

where 

`$SRC_LOCATION` is location of atlasVG sources

`EXAMPLE.COM` is your web-site's name

**Note**: 
* `fastcgi_pass` should point to an existing socket, be it unix socket (mind the php version) or ip address + port. Check your php-fpm's `www.conf` to find out the current configuration and/or change it.
* the above configuration uses pre-generated self-signed SSL certificates, some nginx versions require you to generate them manually

## Set correct permissions

* check `www.conf` again to find `user` and `group` directive used by fpm
* set correct ownership on atlasvg sources:

`chown -R $user:$group $SRC_LOCATION`

where `$user` and `$group` are taken from `www.conf`

* create a symlink from sites-enabled to the newly created configuration

`ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/example.com`

* (re)move default vhost, for example

`mv /etc/nginx/sites-enabled/default /tmp/`

* restart nginx

`service nginx restart`