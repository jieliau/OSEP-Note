# Application Whitelist

## Fundamental

* Leverage LOLBAS or LOLBIN
* Application whitelisting solution is installed
  * Filter driver
  * HyperVisor

## Theory

* Microsoft kernel-mode _<mark style="color:red;">**PsSetCreateProcessNotifyRoutineEx**</mark>_ API registers a notification callback which allows the execution of a provided kernel-mode function every time a new process is created
* Application whitelisting software uses a custom driver to register a callback function through this API
  * The callback is then invoked every time a new process is created&#x20;
* Microsoft provides multiple native application whitelisting solutions
  * Prior Windows 7
    * _**Software Restriction Policies**_ (_**SRP**_)
    * AppLocker supersets SRP
  * Windows 10
    * _**Device Guard**_ , rebranded as _**Windows Defender Application Control**_ (_**WDAC**_)
      * Enforced from HyperVisor
      * Builds on tops of&#x20;
        * Virtualization-based Security
        * HyperVisor Code Integrity
  * AppLocker
    * _**APPID.SYS**_ : kernel-mode driver
    * _**APPIDSVC**_ : user-mode service
      * Manages the whitelisting ruleset and identifies applications when they are run based on the callback notifications from APPID.SYS
