Describe CurrentTraffic here.


Have to enable ```ip flow ingress``` on inbound interface (newer versions)
older versions ```ip route-cache flow```  
also ```ip flow timeout 5``` when exporting flows
```
show ip cache flow (detail)
show ip cache flow | in K
show ip cache flow | in [0-9][0-9][0-9][0-9]_$
show ip cache flow | in Fa0/1
```
