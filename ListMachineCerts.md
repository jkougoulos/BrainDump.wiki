Describe ListMachineCerts here.

remote cmd one liner:
```
psexec \\pcname powershell -Inputformat None -Command  "dir Cert:\LocalMachine\My|ForEach-Object{$x=($_.Extensions|Where-Object{$_.Oid.FriendlyName-eq\"subject alternative name\"});if($x-eq$Null){$a=\"NOSAN\";}else{$a=$x.Format(0);}Write-Output $($_.Subject+\"/\"+$a+\"/\"+$_.Issuer)}"
```
