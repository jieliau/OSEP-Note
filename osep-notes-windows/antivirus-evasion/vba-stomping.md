# VBA Stomping

## MS Office Format

* .doc and .xls extensions rely on the very old and partially-doc proprietary **Compound File Binary Format**, which can combine multiple files into a single file
* .docm and .xlsm are more open file format&#x20;
  * Word and Excel docs using the modern macro-enabled formats can be unzipped with 7-zip and the contents inspected in a hex editor

## Bypass Manual Detection

* Use FlexHEX to open OLE compound file
* Inspect PROJECT file
* Find string Module=NewMacros and replace it to 0 byte

## PerformanceCache

### P-code

A cached and compiled version of the VBA textual code

<figure><img src="../.gitbook/assets/Screen Shot 2024-07-27 at 5.36.53 PM.png" alt=""><figcaption></figcaption></figure>

If the doc is opend on a computer that uses the same version of MS Word installed in the default location, the VBA source code is ignored and the P-code is executed instead

<mark style="color:red;">**If in this situation, the VBA source code can be removed, the P-code will be executed and help us bypass detection !!!**</mark>

* Win32 APIs is inside NewMacros
* MS Office version/Edition and VBA DLL info is inside \_VBA\_PROJECT
* Delete all VBA shellcode runner in NewMacros
  * Insert Zero Block
