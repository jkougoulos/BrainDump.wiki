Describe Fail2Ban here.

Ban manually (where ssh is the jail):
```
fail2ban-client set ssh banip xx.yy.zz.kk
```

UnBan manually (where ssh is the jail):
```
fail2ban-client set ssh unbanip xx.yy.zz.kk
```



status:
```
fail2ban-client status ssh
```
