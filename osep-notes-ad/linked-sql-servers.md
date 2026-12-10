# Linked SQL Servers

We can re-utilise the technique learned in the MSSQL module to see if there is any linked SQL server to do either lateral movement or privilege escalation

## Enumeration

```powershell
PS C:\> setspn -T prod -Q MSSQLSvc/*
PS C:\> setspn -T corp1 -Q MSSQLSvc/*
PS C:\> setspn -T corp2.com -Q MSSQLSvc/*
```

Try to re-write the code developed in the previous SQL module to test other MS-SQL servers login

If our un-privileged user can login to other MS-SQL servers, try stored procedure _sp\_linkedservers_ to test the linked servers

```sql
EXEC sp_linkedservers;
```

And try to check the login context, if we could find the sa on the lined server. We could easily to to the lateral movement and privilege escalation
