# Privilege Escalation

## Possible Ways

* If we could obtain higher privileges in the database would be to authenticate with a user that has _sysadmin_ role membership
* The different approach relies on Impersonation
  * **EXECUTE AS**
    * **EXECUTE AS LOGIN = 'sa'**
    * **EXECUTE AS USER = 'dbo'**
