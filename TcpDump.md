Describe TcpDump here.

```
diag sniffer packet interface 'filter' debuglevel packets (a)

eg: diag sniffer packet VID23 'host 1.1.1.1' 4 10
eg: diag sniffer packet any 'host 1.1.1.1' 4 10

all interfaces: any
```

debuglevel 4 -> ip headers
debuglevel 5 -> add ip data
debug level 6 -> add ethernet header in data (dst mac strange)

a = absolute timestamp

see:
http://kb.fortinet.com/kb/viewContent.do?externalId=11186


Capture SYN/SYNACK
```
( (tcp[tcpflags] & (tcp-syn)) != 0 ) 
```

Capture SYN only
```
( tcp[tcpflags] == tcp-syn )
```


F5 more info:
```
-i intf:nnn
nnn level of f5 specific details
```
