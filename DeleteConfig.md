Describe DeleteConfig here.

using rancid's clogin:
```
clogin -c "delete /force nvram:startup-config\n; delete /force flash:*txt\n ;delete /force flash:env_vars\n; reload\n" ap.ip.xx.xx
```
