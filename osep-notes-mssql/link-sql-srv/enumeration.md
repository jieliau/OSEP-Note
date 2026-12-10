# Enumeration

The first step is to enumerate other servers linked to the current SQL server you are currently on

## sp\_linkedservers

To use this stored procedure to enumerate the linked servers

```csharp
// Add below code to output the linked SQL srv

    String execCmd = "EXEC sp_linkedservers;";
    SqlCommand command = new SqlCommand(execCmd, con);
    SqlDataReader reader = command.ExecuteReader();
    while (reader.Read())
    {
        Console.WriteLine("Linked SQL server: " + reader[0]);
    }
    reader.Close();
```
