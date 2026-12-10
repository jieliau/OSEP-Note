# Concept

## Basic Concept

* The forest trust is transitive, but not transitive between multiple forest
* corp1.local has bi-direction trust with corp2.local
  * dev.prod.corp1.local will trust dev.prod.corp2.local
* External trust is also non-transitive
* The inter-forest transitive and non-transitive concept applies to the non-Windows Kerberos environment
  * Linux realm
* We can enumerate across the forests but access to the service depends on group membership

## Selective Authentication

* If it's configured
  * A mapping is created that only allows selected users to query information
  * It's hard to confgiure and desigen
