Describe TopBytes here.

```
clogin -c "show conn" 10.x.x.x | grep "^TCP" | awk ' { print $5, $3, $9 } ' | sed 's/,//g'  | egrep -v "net.local.*net.dmz" | sort -k 3n,3n
```
