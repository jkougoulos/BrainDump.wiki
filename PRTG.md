Describe PRTG here.

List all devices
```
wget -O - -o /dev/null 'http://prtg:8080/api/table.xml?username=theuser&password=thepass&content=devices&output=csvtable&columns=objid,device
```


Duplicate/Clone Sensor
```
 curl "http://prtg:8080/api/duplicateobject.htm?username=theuser&password=thepass&id=456&name=newname&targetid=123
```

get values for sensors
```
http://prtg:8080/api/table.xml?username=theuser&password=thepass&content=sensors&output=csvtable&columns=objid,device,sensor,lastvalue&filter_device=@sub(AP_)&filter_sensor=@sub(Assoc)
```
