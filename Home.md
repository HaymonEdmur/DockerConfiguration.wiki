# Welcome to the DockerConfiguration wiki!

### Installation:
Access Docker website and download only the binaries for Linux. This binary will be a compressed tar file. Extract this to
/usr/local/sbin directory

Docker Daemon Configuration file:
Default location /etc/docker/daemon.json Other file location can be specified by --config-file option
 
**/etc/docker/daemon.json**
```
{
   "pidfile"         : "/var/run/docker.pid",
   "storage-driver"  : "overlay2",
   "data-root"       : "/var/DockerData"
}
```
|Parameter |Description |
|-----------|-------------|
| pidfile   | dockerd daemon process id file |
| storage-driver | File System. Default is aufs. overlay2 is the latest which improves performance |
| data-root      | Locally pulled images, volumes and related configuration storage for docker daemon default `/var/lib/docker` |

