# How to configure EC2 instance for static IP address and hostname
* Get Elastic IP address
* Use Route53 to add subdomain with IP address
* Use <code>hostnamectl</code> to set static hostname 
```
# hostnamectl set-hostname --static boston.com 
```
* Edit following file <code>/etc/cloud/cloud.cfg</code> and add following line
```
   preserve_hostname: boston.com
```
* Reboot or restart instance and use boston.com in ssh session