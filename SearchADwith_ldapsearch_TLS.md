Describe SearchADwith_ldapsearch_TLS here.

```
export LDAPTLS_REQCERT=never
ldapsearch  -b "DC=koko,DC=local" -s sub -D "koko@koko.local" -x -H ldaps://10.10.17.13   -W "(&(cn=i*))" dn
```
