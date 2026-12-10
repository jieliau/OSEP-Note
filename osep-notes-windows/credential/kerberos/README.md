# Kerberos

* NTLM authentication works through challenge and response
* Kerberos authentication uses ticketing system
  * Domain Controller works as KDC (Key Distribution Center)
  * Steps
    * AS\_REQ - Authentication Server Request
      * timestamp encrypted using hash (current username/password)
    * AS\_REP - Authentication Server Reply
      * session key
        * Encrypted by user password hash
      * TGT - Ticket Granting Ticket
        * Encrypted by a session key only known to the KDC (krbtgt password hash)
        * user information
        * group membership
        * domain
        * timestamp
        * IP address
        * session key
    * TGS\_REQ - Ticket Granting Service Request
      * user
      * timestamp
      * SPN (Service Principle Name)
      * TGT
    * TGS\_REP - Ticket Granting Server Reply
      * SPN
      * session key : used between the client and SPN
      * service ticket
        * username
        * group membership
        * newly-created session key
    * AP\_REQ - Application Request
      * username
      * timestamp
    * AP\_REP - Application Response
