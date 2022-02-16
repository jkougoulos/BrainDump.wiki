Describe Erlang here.

run etop against other node:
```
erl -sname observer -hidden -setcookie thecookie -run etop -node erlanemesys@dubuntu

to remove "Erlang top got garbage:"
erl -sname observer -hidden -setcookie thecookie -run etop -node erlanemesys@dubuntu -tracing off

```
