# systemd commands

> Add `docker.service` and `docker.socket` files in `/usr/lib/system/systemd directory`. 

```
# cd /usr/lib/systemd/system
# ls -l docker.*
-rw-r--r--. 1 root root 203 Jan 16 18:12 docker.service
-rw-r--r--. 1 root root 198 Jan 16 18:26 docker.socket

# systemctl daemon-reload
# systemctl enable docker 
# systemctl start docker 

```

