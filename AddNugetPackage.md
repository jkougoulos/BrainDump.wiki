Describe AddNugetPackage here.

```
Install-PackageProvider nuget
get-PackageProvider
Get-PackageSource
Register-PackageSource -Name Nuget -Location "http://www.nuget.org/api/v2" –ProviderName Nuget -Trusted
find-package libcurl*
```

Example powershell usage:
```
   $libcurlpath = (Get-Package libcurl.NET.*).Source | Split-Path
    $env:Path += $( ";" + $libcurlpath + "\build;" )

    Add-Type -Path $( $libcurlpath + '\lib\net45\libcurl.NET.dll')
```


See loader exceptions
```
$error[0].Exception.LoaderExceptions
```
