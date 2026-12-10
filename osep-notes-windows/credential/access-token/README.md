# Access Token

* Access token
  * Integrity levels
  * Privileges
* Local administrator receives 2 access tokens
  * Medium
  * High (Run as administrator)
* UAC (User Account Control) links 2 tokens to a single user
  * Local administrator regulated by UAC is also called split-token administrator
* Can add/modify privilege&#x20;
  * Win32 _**LsaAccountRights**_&#x20;
  * Group policy
  * _**secpol.msc**_ locally
* Impersonation Tokens have 4 levels
  * Anonymous : enumeration information
  * Identification : enumeration information
  * Impersonation
  * Delegation
