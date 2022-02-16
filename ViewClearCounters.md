Describe ViewClearCounters here.

To show the statistics of policy <policy_id>:

```
# diag firewall iprope show 100004 <policy_id>
```
For example:
```
# diag firewall iprope show 100004 2
idx=2 pkts/bytes=1732/262451
```
To clear the statistics for this policy:
```
# diag firewall iprope clear 100004 2 

# diag firewall iprope show 100004 2
idx=2 pkts/bytes=0/0
```
