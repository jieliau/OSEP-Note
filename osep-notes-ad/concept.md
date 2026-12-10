# Concept

* Every elements in AD are all objects with an associated set of access permission, e.g. user, computer and group
* Access to an object is controlled by DACL - Discretionary Access Control List
  * ACE - Access Control Entries
    * SDDL - Security Descriptor Definition Language

## SDDL

```
ace_type;ace_flags;rights;object_guid;inherit_object_guid;account_sid
```

For example

```
(A;;RPWPCCDCLCSWRCWDWOGA;;;S-1-1-0)

AceType:
A = ACCESS_ALLOWED_ACE_TYPE

Access rights:
RP = ADS_RIGHT_DS_READ_PROP
WP = ADS_RIGHT_DS_WRITE_PROP 
CC = ADS_RIGHT_DS_CREATE_CHILD 
DC = ADS_RIGHT_DS_DELETE_CHILD 
LC = ADS_RIGHT_ACTRL_DS_LIST 
SW = ADS_RIGHT_DS_SELF
RC = READ_CONTROL
WD = WRITE_DAC
WO = WRITE_OWNER
GA = GENERIC_ALL

Ace Sid:
S-1-1-0
```
