Describe NtpPeriodic here.

ntpdate is obsolete, disable it and use ntpd

```
Create a file /etc/cron.d/ntpd containing the following crontab:
15 * * * * root /usr/sbin/ntpd -q -u ntp:ntp
add "exit 0" in /etc/default/ntpdate first line
```
