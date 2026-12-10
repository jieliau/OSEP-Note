# UnSafeNativeMethods

## PowerShell to get current assembly

```powershell
[appdomain]::currentdomain.getassemblies() | Sort-Object -Property fullname | Format- Table fullname
```

* Leverage Dynamic Lookup to lookup of function address
  * _<mark style="color:red;">**GetModuleHandle**</mark>_
  * _<mark style="color:red;">**GetProcAddress**</mark>_

<pre class="language-powershell"><code class="lang-powershell">function LookupFunc {
<strong>    Param ($moduleName, $functionName)
</strong>
    $assem = ([AppDomain]::CurrentDomain.GetAssemblies() |
    Where-Object { $_.GlobalAssemblyCache -And $_.Location.Split('\\')[-1].
        Equals('System.dll') }).GetType('Microsoft.Win32.UnsafeNativeMethods')
    $tmp=@()
    $assem.GetMethods() | ForEach-Object {If($_.Name -eq "GetProcAddress") {$tmp+=$_}} return $tmp[0].Invoke($null, @(($assem.GetMethod('GetModuleHandle')).Invoke($null,@($moduleName)), $functionName))
}
</code></pre>
