# Authentication

There are 2 stages for MSSQL authentication

## Stage 1

The traditional login is required

* SQL server login
* Windows account-based authentication
  * Kerberos TGS

## Stage 2

The login is mapped to a database user account

* A login such as _sa_ will be mapped to _dbo_ user, which is _sysadmin_ role
* Others not mapped, will be mapped to guest that will get public role

## Login C# Code

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Data.SqlClient;

namespace SQL 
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

            String querylogin = "SELECT SYSTEM_USER;";
            SqlCommand command = new SqlCommand(querylogin, con);
            SqlDataReader reader = command.ExecuteReader();

            reader.Read();
            Console.WriteLine("Logged in as: " + reader[0]);
            reader.Close();
    
            String querypublicrole = "SELECT IS_SRVROLEMEMBER('public');";
            command = new SqlCommand(querypublicrole, con);
            reader = command.ExecuteReader();
            reader.Read();
            Int32 role = Int32.Parse(reader[0].ToString());
            if(role == 1)
            {   
                Console.WriteLine("User is a member of public role");
            }   
            else
            {   
                Console.WriteLine("User is NOT a member of public role");
            }
            reader.Close();

            con.Close();

        }
    }
}
```
