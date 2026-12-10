# Enumeration

We could either use the native command to query domain controller to locate MS-SQL server or use the [GetUserSPNs.ps1](https://github.com/nidem/kerberoast/blob/master/GetUserSPNs.ps1)

```powershell
# Native command
C:\> setspn -T XDRLAB -Q MSSQLSvc/*

# 3rd party PowerShell
PS C:\> . .\GetUserSPNs.ps1
```
