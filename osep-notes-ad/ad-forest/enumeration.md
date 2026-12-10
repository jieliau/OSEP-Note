# Enumeration

Commands to enumerate the domain trust

```powershell
# Old school command
C:\> nltest /trusted_domains

# PowerShell commands
PS C:\> ([System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()).GetAllTrustRelationships()

PS C:\> . .\PowerView.ps1
PS C:\> Get-DomainTrust -API
PS C:\> Get-DomainUser -Domain XDRLAB.LOCAL
```
