# How to add web Application URL to Nginx configuration 

* In following configuration directory create your file <code>mywebapp.conf</code>
```
  # cd  /etc/nginx/conf.d 
```
* Application configuration 
```
  # cat /etc/nginx/conf.d/mywebapp.conf 
  server {
  listen 81;
  server_name nginx-hostname-dns;

  location / {
    proxy_pass http://BackendLinuxServer:####/;
  }
}
```
> BackendLinuxServer can be EC2 instance or AWS internal load balancer 

# Shake Nginx 
```
# nginx -t 
# nginx -s reload 
```