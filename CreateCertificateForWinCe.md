Describe CreateCertificateForWinCe here.

Create AD account
Allow in Radius this account
Request exportable certificate
Export from IE to .pfx file (export the key too)
```
openssl pkcs12 -in koko.pfx -nocerts -out koko.rsa
openssl pkcs12 -in koko.pfx -clcerts -nokeys -out koko.cer
openssl rsa -in koko.rsa -outform PVK -pvk-strong -out koko.pvk
```

copy koko.cer & koko.pvk to CE device (filename should be the same between the two files)
import cert & private key
