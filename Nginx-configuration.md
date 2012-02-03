Configuring nginx to serve Rapila sites is quite straightforward:

```
server {
        listen       80 default_server;

        root   /var/server/www/;

        location ~ \.php$ {
                # Your PHP-FMP or php-fcgi proxy config here
        }

        location ~ ^\/(base\/web|plugins\/(\w|_)+\/web|site\/web) {
                try_files $uri /index.php?path=$uri$args;
        }
        location / {    
                rewrite ^ /index.php?path=$uri;
        }
}
```