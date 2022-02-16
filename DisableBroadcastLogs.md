Describe DisableBroadcastLogs here.

To disable this type of message, up to and including FortiOS v4.0 MR2, then configure as follows:
```
FGT1KB3909600062 # config log syslogd filter
FGT1KB3909600062 (filter) # set other-traffic disable
```

The command 'set other-traffic' was renamed as 'set extended-traffic-log' in FortiOS v4.0 MR3.
```
FGT1KB3909600062 # config log syslogd filter
FGT1KB3909600062 (filter) # set extended-traffic-log disable
```

in v5.0: (by me)
```
(global) # show log syslogd filter
config log syslogd filter
    set local-traffic disable
    set multicast-traffic disable
end
```
