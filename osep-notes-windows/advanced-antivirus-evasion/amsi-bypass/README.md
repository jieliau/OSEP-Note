# AMSI Bypass

* AMSI captures every PowerShell, Jscript, VBScript, VBA, .NET command and script at run-time and passes it to the local AV for inspection
* PowerShell -> AMSI.DLL -> Windows Defender&#x20;
* AMSI APIs
  * _<mark style="color:red;">**AmsiInitialize**</mark>_
  * _<mark style="color:red;">**AmsiOpenSession**</mark>_
  * _<mark style="color:red;">**AmsiScanString**</mark>_
  * _<mark style="color:red;">**AmsiScanBuffer**</mark>_

## Frida-tools

```bash
frida-trace -p 1234 -x amsi.dll -i Amsi*
```
