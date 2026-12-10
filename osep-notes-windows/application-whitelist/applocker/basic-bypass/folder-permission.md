# Folder Permission

## Locate User-Writable Folder

```bash
# inside SysInternalSuite
C:\Users\vuln\Downloads\SysinternalsSuite>.\accesschk.exe /accepteula "student" C:\Windows -wus

Accesschk v6.15 - Reports effective permissions for securable objects 
Copyright (C) 2006-2022 Mark Russinovich
Sysinternals - www.sysinternals.com

RW C:\Windows\Tasks
...
```

## Use icacls to Check each Writable Folder

```bash
C:\Users\vuln\Downloads\SysinternalsSuite>icacls.exe C:\Windows\Tasks 
C:\Windows\Tasks NT AUTHORITY\Authenticated Users:(RX,WD)
                BUILTIN\Administrators:(F) 
                BUILTIN\Administrators:(OI)(CI)(IO)(F) 
                NT AUTHORITY\SYSTEM:(F)
                NT AUTHORITY\SYSTEM:(OI)(CI)(IO)(F) 
                CREATOR OWNER:(OI)(CI)(IO)(F)
Successfully processed 1 files; Failed processing 0 files
```
