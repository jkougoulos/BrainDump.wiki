Describe Denali_16.3x_UpgradeProcedure here.

```
request platform software package clean switch all file flash:   // Cleanup
copy scp://user@192.5.28.11//home/user/images/cat3k_caa-universalk9.16.03.05.SPA.bin flash:   // Copy file
dir  // check if it is there
request platform software package install switch all file flash:cat3k_caa-universalk9.16.03.05.SPA.bin new auto-copy  // upgrade
dir   // check 5x .pkg & updated packages.conf
reload  // reboot
if switch is using mgmt port, shutdown the port from parent after reload confirmation, wait 5 min.
time to upgrade 6-10+ min
```
