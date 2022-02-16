Describe OpenLDAPcertdb here.

List:
```
certutil -L -d /etc/openldap/certs -h all
```

Add:
```
certutil -d /etc/openldap/certs -A -n "XXXX root" -t CT,, -a -i /home/user/root.pem
```
