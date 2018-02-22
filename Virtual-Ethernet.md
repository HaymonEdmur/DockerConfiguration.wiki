# Virtual Ethernet 
## Virtual Ethernet Configuration 
> Virtual ethernet is like a UNIX named pipe. 
> By default both ends are in root netns. Hence both ends are visible in root netns.

```
# ip link add Z0 type veth peer name Z1
```
> Z1 and Z2 and two ends of virtual ethernet visible in root name space. 
```
# ip addr show dev Z1
2: Z1@Z0: <BROADCAST,MULTICAST,M-DOWN> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether 52:18:87:20:14:5e brd ff:ff:ff:ff:ff:ff

# ip addr show dev Z0
3: Z0@Z1: <BROADCAST,MULTICAST,M-DOWN> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether 7e:78:e6:86:eb:8a brd ff:ff:ff:ff:ff:ff

```
## Connecting two network spaces 
> Keep Z0 in root namespace
> Add Z1 to braintree namespace 
> If Z1 is added to braintree then it won't be visible in root space

```
# ip link set Z1 netns braintree
```
## Configure Virtual Ethernet IP addresses
