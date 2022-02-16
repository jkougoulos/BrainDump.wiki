Describe RestartWindowsServiceFromLinux here.


```
apt-get install samba-common samba-common-bin
```


Stop Wired Autoconfig (dot1x for windows on wired network)
```
net rpc service stop dot3svc -I ip.add.re.ss -U DOMAIN\\adminuser%password
```

Start Wired Autoconfig (dot1x for windows on wired network)
```
net rpc service start dot3svc -I ip.add.re.ss -U DOMAIN\\adminuser%password
```

List Services
```
net rpc service list -I ip.add.re.ss -U DOMAIN\\adminuser%password
```
