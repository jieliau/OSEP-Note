# Process Injection and Migration

## Targets

* _<mark style="color:red;">**explorer.exe**</mark>_
  * User desktop experience
* _<mark style="color:red;">**svchost.exe**</mark>_
  * Perform network communication

## Working Flow

* Windows-based process injection by opening a channel from one process to another  through
  * _<mark style="color:red;">**OpenProcess**</mark>_
  * _<mark style="color:red;">**VirtualAllocEx**</mark>_
  * _<mark style="color:red;">**WriteProcessMemory**</mark>_
  * _<mark style="color:red;">**CreateRemoteThread**</mark>_

## Security Descriptor

Specify the file permissions of the executable and access rights

Usually to block privilege elevation

## Integrity Level

* Low
* Medium
* High
* SYSTEM
