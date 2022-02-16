Describe ChangeDescriptionOfDistributedApp here.


```
$class = Get-SCOMClass -Name "Service_xxxxx"  # or -DisplayName "xxxxx"
$scomclassinst = Get-SCOMClassInstance -Class $class
$displayname = $scomclassinst | Select-Object -ExpandProperty *.Displayname
$displayname.Value = "my nice description"
$scomclassinst.Commit()
```
