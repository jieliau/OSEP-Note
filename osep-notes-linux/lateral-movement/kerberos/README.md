# Kerberos

## Concept

Linux machine can still use Kerberos to authenticate the AD. In Linux, it uses realm trust. Once domain user login to the Linux machine, there will be the assigned credential cache file to contain the requested Kerberos tickets

## Commands

```bash
# Cached Credential file
administrator@xdrlab.local@oseplinux:/$ env | grep KRB5CCNAME
KRB5CCNAME=FILE:/tmp/krb5cc_1382200500_UicH3H

# To acquire TGT
jieliau@oseplinux:/tmp$ kinit
Password for jieliau@XDRLAB.LOCAL: 

# To list TGT ticket
jieliau@oseplinux:/tmp$ klist
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: jieliau@XDRLAB.LOCAL

Valid starting       Expires              Service principal
2024-09-11T04:56:10  2024-09-11T14:56:10  krbtgt/XDRLAB.LOCAL@XDRLAB.LOCAL
	renew until 2024-09-12T04:56:03

# Once we have the TGT, we can use ldap to search SPN
jieliau@oseplinux:/tmp$ ldapsearch -Y GSSAPI -H ldap://winad2019.xdrlab.local -D "jieliau@XDRLAB.LOCAL" -W -b "dc=XDRLAB,dc=LOCAL" "servicePrincipalName=*" servicePrincipalName
Enter LDAP Password: 
SASL/GSSAPI authentication started
SASL username: jieliau@XDRLAB.LOCAL
SASL SSF: 256
SASL data security layer installed.
# extended LDIF
#
# LDAPv3
# base <dc=XDRLAB,dc=LOCAL> with scope subtree
# filter: servicePrincipalName=*
# requesting: servicePrincipalName 
#

# WINAD2019, Domain Controllers, xdrlab.local
dn: CN=WINAD2019,OU=Domain Controllers,DC=xdrlab,DC=local
servicePrincipalName: Dfsr-12F9A27C-BF97-4787-9364-D31B6C55EB04/WinAD2019.xdrl
 ab.local
servicePrincipalName: ldap/WinAD2019.xdrlab.local/ForestDnsZones.xdrlab.local
servicePrincipalName: ldap/WinAD2019.xdrlab.local/DomainDnsZones.xdrlab.local
servicePrincipalName: DNS/WinAD2019.xdrlab.local
...

# To request TGS
jieliau@oseplinux:/tmp$ kvno MSSQLSvc/mssqlsrv.xdrlab.local:1433
MSSQLSvc/mssqlsrv.xdrlab.local:1433@XDRLAB.LOCAL: kvno = 4

# List all the tickets including TGS
jieliau@oseplinux:/tmp$ klist 
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: jieliau@XDRLAB.LOCAL

Valid starting       Expires              Service principal
2024-09-11T04:56:10  2024-09-11T14:56:10  krbtgt/XDRLAB.LOCAL@XDRLAB.LOCAL
	renew until 2024-09-12T04:56:03
2024-09-11T04:59:22  2024-09-11T14:56:10  ldap/winad2019@
	renew until 2024-09-12T04:56:03
2024-09-11T04:59:22  2024-09-11T14:56:10  ldap/winad2019@XDRLAB.LOCAL
	renew until 2024-09-12T04:56:03
2024-09-11T05:03:56  2024-09-11T14:56:10  MSSQLSvc/mssqlsrv.xdrlab.local:1433@XDRLAB.LOCAL
	renew until 2024-09-12T04:56:03

```
