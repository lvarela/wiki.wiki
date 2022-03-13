
Remote Admin
```
Enable-PsRemoting -Force
netsh advfirewall firewall add rule name="WinRM-HTTP" dir=in localport=5985 protocol=TCP action=allow
```

Enable SMB-in port for file uploads
```
dism /Online /Cleanup-Image /StartComponentCleanup
```

Install OpenSSH
```
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls, [Net.SecurityProtocolType]::Tls11, [Net.SecurityProtocolType]::Tls12, [Net.SecurityProtocolType]::S
sl3

curl -Uri http://chocolatey.org/install.ps1 -UseBasicParsing -OutFile install.ps1


choco install openssh


 C:\Program Files\OpenSSH-Win64> .\install-sshd.ps1
```


Install SQL Server
```
Setup.exe /qs /ACTION=Install /FEATURES=SQLEngine,Conn /INSTANCENAME=MSSQLSERVER /SQLSVCACCOUNT="<DomainName\UserName>" /SQLSVCPASSWORD="<StrongPassword>" /SQLSYSADMINACCOUNTS="<DomainName\UserName>" /SECURITYMODE=SQL /SAPWD="pass" /AGTSVCACCOUNT="NT AUTHORITY\Network Service" /TCPENABLED=1 /IACCEPTSQLSERVERLICENSETERMS
```
Enable Remote IIS
https://docs.microsoft.com/en-us/iis/manage/remote-administration/remote-administration-for-iis-manager#:~:text=To%20enable%20remote%20connections%20using%20IIS%20Manager%2C%20click,Enable%20Remote%20Connections%20check%20box%20under%20Remote%20Connections.

