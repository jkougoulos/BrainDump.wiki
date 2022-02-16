Describe RestartServiceFromLinux here.

```
net rpc service list -I hostnameorip -U username%password -W DOMAIN
net rpc service status thesvcname -I hostnameorip -U username%password -W DOMAIN
net rpc service stop thesvcname -I hostnameorip -U username%password -W DOMAIN
net rpc service start thesvcname -I hostnameorip -U username%password -W DOMAIN

```
