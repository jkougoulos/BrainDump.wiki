Describe GetRemoteServerCertificate here.

```
openssl s_client -showcerts -connect host:443
```

with SNI:
```
openssl s_client -showcerts -servername xxx -connect host:443
```

verify certificate:
```
 openssl s_client -debug -connect host:443 -CAfile /etc/ssl/certs/ca-certificates.crt
and expect return code 0
```


with decode 
```
openssl s_client -showcerts -connect host:443 2>/dev/null | openssl x509 -text 
```
