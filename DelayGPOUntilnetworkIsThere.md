Describe DelayGPOUntilnetworkIsThere here.

https://support.microsoft.com/en-us/kb/2421599

Resolution
To workaround the issue, you can set a registry value to delay the application of Group Policy:

1.  Click Start , click Run , type regedit , and then click OK . 

2.  Expand the following subkey:
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon 

3.  Right-click Winlogon , point to New , and then click DWORD Value . 

4.  To name the new entry, type GpNetworkStartTimeoutPolicyValue , and then press ENTER. 

5.  Right-click GpNetworkStartTimeoutPolicyValue , and then click Modify . 

6.  Under Base , click Decimal . 

7.  In the Value data box, type 60 , and then click OK . 

8.  Quit Registry Editor, and then restart the computer. 

9.  If the Group Policy startup script does not run, increase the value of the GpNetworkStartTimeoutPolicyValue registry entry.  
