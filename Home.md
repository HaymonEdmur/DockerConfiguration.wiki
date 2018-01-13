# Welcome to the DockerConfiguration wiki!

### Installation:
Access Docker website and download only the binaries for Linux. This binary will be a compressed tar file. Extract this to
/usr/local/sbin directory

Docker Daemon Configuration file:
Default location /etc/docker/daemon.json Other file location can be specified by --config-file=<file-path>
 
`{
   "pidfile"         : "/var/run/docker.pid",
   "storage-driver"  : "overlay2",
   "data-root"       : "/var/DockerData"
 }`