```
Enable-PsRemoting -Force
netsh advfirewall firewall add rule name="WinRM-HTTP" dir=in localport=5985 protocol=TCP action=allow


Enable SMB-in port for file uploads

dism /Online /Cleanup-Image /StartComponentCleanup

```