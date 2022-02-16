Describe SearchAD_with_kerberos here.

prerequisite:
aptitude install libsasl2-modules-gssapi-mit
```
kinit
ldapsearch  -b "DC=koko,DC=local" -s sub  -H ldap://10.10.17.13 -Y GSSAPI "(&(cn=i*))" dn
```

with TLS:
```
ldapsearch  -b "DC=koko,DC=local" -s sub  -H ldaps://10.10.17.13 -Y GSSAPI -O maxssf=0 "(&(cn=k*))" dn
```
