# Enumeration

## Commands

```powershell
PS C:\> ([System.DirectoryServices.ActiveDirectory.Forest]::GetCurrentForest()).GetAllTrustRelationships()

PS C:\> Get-DomainTrust -Domain xdrlab1.local

PS C:\> Get-DomainTrustMapping

# If forest trust is built, we can query the public information in other forest, for example, user
PS C:\> Get-DomainUser -Domain xdrlab2.local

# To query the group information in other forest
PS C:\> Get-DomainForeignGroupMember -Domain xdrlab2.local
```
