# Tables
A table is added in kernel. User cannot add a new table by CLI. Following are the standard tables. 
1. filter 
2. nat
3. mangle
4. raw
5. security 

# Chains 
A chain is an ordered set of rules. A rule can be inserted/deleted/appended to a chain. A user can add a new chain. 
```
Chain-X = { Rule1, Rule2, Rule3, ...., Policy }
If ( packet ~ Rule1 ) then
     take action specified by Rule1
else if ( packet ~ Rule2 ) then
     take action specified by Rule2
....
else 
     Policy = { ACCEPT, DROP, REJECT ... }
```
These are 3 predefined chains in the filter table to which we can add rules for processing IP packets passing through those chains. These chains are:

Chain | Description 
--- | --- 
**INPUT** | All packets destined for the host computer.
**OUTPUT** | All packets originating from the host computer.
**FORWARD** | All packets neither destined for nor originating from the host computer, but passing through (routed by) the host computer. This chain is used if you are using your computer as a router.

![iptables_small](https://user-images.githubusercontent.com/35385632/41823047-46d45228-77c7-11e8-9d1d-10c4f302a743.png)

# List of all chains in each table 
```
# iptables -t filter -L | grep -iw chain | awk '{print NR,$2}'
1 INPUT
2 FORWARD
3 OUTPUT
4 DOCKER1
5 DOCKER2
6 DOCKER3

iptables -t nat -L | grep -iw chain | awk '{print NR,$2}'
1 PREROUTING
2 INPUT
3 OUTPUT
4 POSTROUTING
5 OUTPUT_direct
6 POSTROUTING_ZONES
7 POSTROUTING_ZONES_SOURCE
8 POSTROUTING_direct
9 POST_public
10 POST_public_allow
11 POST_public_deny
12 POST_public_log
13 PREROUTING_ZONES
14 PREROUTING_ZONES_SOURCE
15 PREROUTING_direct
16 PRE_public
17 PRE_public_allow
18 PRE_public_deny
19 PRE_public_log

iptables -t mangle -L | grep -iw chain | awk '{print NR,$2}'
1 PREROUTING
2 INPUT
3 FORWARD
4 OUTPUT
5 POSTROUTING
6 FORWARD_direct
7 INPUT_direct
8 OUTPUT_direct
9 POSTROUTING_direct
10 PREROUTING_ZONES
11 PREROUTING_ZONES_SOURCE
12 PREROUTING_direct
13 PRE_public
14 PRE_public_allow
15 PRE_public_deny
16 PRE_public_log

iptables -t raw -L | grep -iw chain | awk '{print NR,$2}'
1 PREROUTING
2 OUTPUT
3 OUTPUT_direct
4 PREROUTING_ZONES
5 PREROUTING_ZONES_SOURCE
6 PREROUTING_direct
7 PRE_public
8 PRE_public_allow
9 PRE_public_deny
10 PRE_public_log

iptables -t security -L | grep -iw chain | awk '{print NR,$2}'
1 INPUT
2 FORWARD
3 OUTPUT
4 FORWARD_direct
5 INPUT_direct
6 OUTPUT_direct

```
# How to add a new chain to a table?
Following command adds a new rule to a security table 
```
# iptables -t security -N BRAINTREE

# iptables -t security -L | grep -iw chain | awk '{print NR,$2}'
Chain INPUT (policy ACCEPT)
Chain FORWARD (policy ACCEPT)
Chain OUTPUT (policy ACCEPT)
Chain BRAINTREE (0 references)
Chain FORWARD_direct (1 references)
Chain INPUT_direct (1 references)
Chain OUTPUT_direct (1 references)
```
# How to delete a chain into a table?
By default a chain is added to filter table.
```
# iptables -t security -X BRAINTREE
```
# How block SSH ?

You want to allow SSH connection only from one Window server. All other servers should not get access to port 22 on Linux server. 
***
Server | IP Address | SSH Access | Linux Server IP
--- | --- | --- | --- 
`window server` | `192.168.1.16` | **All putty to connect Linux Server ** | `192.168.1.35`

For this requirement we can add a new rule in **filter** table in ***INPUT*** chain. 
```
# iptables -t filter -A INPUT -s 192.168.1.16 -p tcp --dport 22 -j ACCEPT 

# iptables -t filter -A INPUT -p tcp --dport 22 -j DROP 

# iptables -t filter -L INPUT --line-number 
Chain INPUT (policy ACCEPT)
num  target     prot opt source               destination
1    ACCEPT     tcp  --  192.168.1.16         anywhere             tcp dpt:ssh
2    DROP       tcp  --  anywhere             anywhere             tcp dpt:ssh

```
# Tables and Chains processing flow

![tables_chains](https://user-images.githubusercontent.com/35385632/41823115-20c71772-77c8-11e8-823f-937b1b30b72c.png)

![tables_chains_stream](https://user-images.githubusercontent.com/35385632/41823158-1acaa266-77c9-11e8-9482-7798c99b72cf.png)

 