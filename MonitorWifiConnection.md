Describe MonitorWifiConnection here.

in Powershell:
```
$i = 0 ; while ($true) { $k = netsh wlan show interface | findstr "Receive" ; $($i.ToString() + " " + $k);  $i++ }
```


even better:
```
$i = 0 ; while ($true) { $k = $(Get-NetAdapter | Where { $_.PhysicalMediaType -eq "Native 802.11"}).LinkSpeed ; $($i.ToString() + " " + $k);  $i++; Start-Sleep -Milliseconds 200 }
```
