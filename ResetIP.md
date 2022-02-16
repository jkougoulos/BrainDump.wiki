Describe ResetIP here.

```
    Type ” netsh winsock reset ” ( without quotes ) in the Command Prompt and press Enter.  ( Winsock is basically a specification of how networking software accesses the network services )
    Type netsh interface ipv4 reset   in command prompt and press Enter. ( For IPv4 address )
    Type netsh interface ipv6 reset   in command prompt and press Enter. ( For IPv6 address )
    ipconfig /flushdns   press Enter. ( Flushes the dns )
```
