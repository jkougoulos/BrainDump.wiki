Describe AddDhcpScope2012 here.

```
PS C:\Users> Add-DhcpServerv4Scope -Name "koko-1N" -StartRange 172.18.117.10 -EndRange 172.18.117.210 -SubnetMask 255.255.255.0
PS C:\Users> Set-DhcpServerv4OptionValue -ScopeId 172.18.117.0 -Router 172.18.117.1
```
