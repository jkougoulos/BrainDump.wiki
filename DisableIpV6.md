Describe DisableIpV6 here.

```
/etc/sysctl.d -> add 60-disable-ipv6.conf with:
-- net.ipv6.conf.all.disable_ipv6 = 1
-- net.ipv6.conf.default.disable_ipv6 = 1
-- net.ipv6.conf.lo.disable_ipv6 = 1
```
