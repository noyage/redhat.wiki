<h2>Static IP Configuration</h2>

Some basic Git commands are:
```
# cd /etc/sysconfig/network-scripts
# cat ifcfg-eth1 
TYPE=Ethernet
BOOTPROTO=static
IPADDR=10.10.49.26
PREFIX=24
GATEWAY=10.10.49.1
DEFROUTE=yes
IPV4_FAILURE_FATAL=yes
IPV6INIT=no
NAME="eth1"
UUID=0db71ade-6113-4a52-971d-b7bc6088c22e
ONBOOT=yes
HWADDR=00:50:56:A7:98:FD  
DNS1=10.10.49.1
DNS2=10.10.49.2
DOMAIN="something.com something-else.com"

```

