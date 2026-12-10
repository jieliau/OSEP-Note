# Keep PowerShell shellcode runner totally in memory

## Reason

* _<mark style="color:red;">**Add-Type**</mark>_ in PowerSehll calls csc compiler and leaves the artifacts on the hard disk
