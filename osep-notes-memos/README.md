# Some Memos

* _**PsExec**_ working flow
  * Auth to SMB
  * Once success, access **DCE/RPC** to access **SCM** (Service Control Manager)
  * Create the service
  * Start the service
* Different privileges
  * _**SeLoadDriverPrivilege**_
    * Needed to load driver&#x20;
  * _**SeImpersonatePrivilege**_
    * Needed to impersonate someone, usually it's SYSTEM
  * _**SeDebugPrivilege**_
    * Needed to use **privilege::debug** in mimikatz
  * _**SeEnableDelegationPrivilege**_
    * Needed to configure constrained delegation
    * Typically enabled for domain admin
* How to disable Windows defender
  * [https://help.cimsystem.com/docs/es/millbox-how-to-disable-windows-defender-via-group-policy](https://help.cimsystem.com/docs/es/millbox-how-to-disable-windows-defender-via-group-policy)
  * [https://www.tenforums.com/tutorials/5918-how-turn-off-microsoft-defender-antivirus-windows-10-a-28.html](https://www.tenforums.com/tutorials/5918-how-turn-off-microsoft-defender-antivirus-windows-10-a-28.html)
* PowerShell to add registry
  * _**New-Item**_
    * To add new parent hive
  * _**New-ItemProperty**_
    * To add child key
* Links
  * [https://hackmd.io/@henry-ko/HyQ56e8eF](https://hackmd.io/@henry-ko/HyQ56e8eF)
  * [https://bishopfox.com/blog/passing-the-osep-exam-using-sliver](https://bishopfox.com/blog/passing-the-osep-exam-using-sliver)
* C2 Frameworks
  * Sliver
    * [https://dominicbreuker.com/post/learning\_sliver\_c2\_01\_installation/](https://dominicbreuker.com/post/learning_sliver_c2_01_installation/)
    * [https://barrymalone.medium.com/sliver-an-awesome-c2-framework-c0257f2f52e4](https://barrymalone.medium.com/sliver-an-awesome-c2-framework-c0257f2f52e4)
    * [https://github.com/BishopFox/sliver](https://github.com/BishopFox/sliver)
  * Mythic
    * [https://docs.mythic-c2.net/](https://docs.mythic-c2.net/)
    * [https://redsiege.com/blog/2023/06/introduction-to-mythic-c2/](https://redsiege.com/blog/2023/06/introduction-to-mythic-c2/)
    * [https://github.com/its-a-feature/Mythic](https://github.com/its-a-feature/Mythic)
    * [https://www.youtube.com/watch?v=kDaebXJFR4o](https://www.youtube.com/watch?v=kDaebXJFR4o)
*   The way to execute Rubeus (or any other malicious executable) in memory on Windows platform

    * Bypass AMSI
      * [https://amsi.fail/](https://amsi.fail/)
    * Disable AMSI functionality
    * Execute it in memory

    ![](<.gitbook/assets/Screenshot 2026-10-04 at 5.37.12 PM.jpg>)
