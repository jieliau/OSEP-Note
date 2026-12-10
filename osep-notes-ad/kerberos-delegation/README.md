# Kerberos Delegation

* Kerberos double-hop issue
  * The frontend service is unable to use user's service ticket to auth the backend service
* Microsoft's Kerberos introduces Kerberos Delegation to solve the double-hop issue
  * Unconstrained Delegation (2000)
  * Constrained Delegation (2003)
  * Resource Based Constrained Delegation (2012)
