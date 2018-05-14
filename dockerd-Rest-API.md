# Docker Rest Queries 

## Version 
```
curl http://192.168.1.25:2375/v1.35/version 
```
## Images
```
http://192.168.1.25:2375/v1.35/images/json
```
## info
```
http://192.168.1.25:2375/v1.35/info
```
## Image history
```
http://192.168.1.25:2375/v1.35/images/alpine/history
```
## Delete image
```
curl -X DELETE -i 'http://192.168.1.25:2375/v1.35/images/alpine'
```
## Volume listing
```
curl -X GET  'http://192.168.1.25:2375/v1.35/volumes'
```