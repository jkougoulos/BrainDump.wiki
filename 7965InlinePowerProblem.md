Describe 7965InlinePowerProblem here.

phone constantly reboots, switch shows:
```
%ILPOWER-3-CONTROLLER_PORT_ERR: Controller port error, Interface Fa0/17: Power given, but link is not up
```

add on interface config:
```
power inline delay shutdown 10 initial 10
```

(or higher values might be required)
