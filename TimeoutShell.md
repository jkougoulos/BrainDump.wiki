Describe TimeoutShell here.

/etc/profile.d
add 601-timeout.sh -> 

```
#!/bin/sh
TMOUT=900
readonly TMOUT
export TMOUT
```
