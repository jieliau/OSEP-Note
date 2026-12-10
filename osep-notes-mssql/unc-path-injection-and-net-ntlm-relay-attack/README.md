# UNC Path Injection and Net-NTLM Relay Attack

## Concept

* We force a SQL server to connect to a SMB share that we control, the connection will include the Net-NTLM hash
  * Crack the hash
  * Relay attack
* Use SQL _**xp\_dirtree**_ procedure
* SMB share usually use UNC - Universal Naming Convention
  * \\\hostname\folder\file
  * If hostname is given as an IP address,
    * Revert Kerberos authentication to NTLM authentication
* NTLM v.s. Net-NTLM
  * Windows user account password are stored locally as NTLM hash
  * When NTLM protocol takes place over the network
    * The challenge and response is created based on the NTLM hash, the resulting hash is called Net-NTLM
    * Same clear text password as the NTLM hash
