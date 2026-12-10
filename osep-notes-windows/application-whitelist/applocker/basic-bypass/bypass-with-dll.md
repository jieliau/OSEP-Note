# Bypass with DLL

## Write Your Executable into DLL

```c
// dllmain.cpp : Defines the entry point for the DLL application.
// Example code to prompt message
#include "pch.h"
#include <Windows.h>

BOOL APIENTRY DllMain( HMODULE hModule,
                       DWORD  ul_reason_for_call,
                       LPVOID lpReserved
                     )   
{
    switch (ul_reason_for_call)
    {   
    case DLL_PROCESS_ATTACH:
    case DLL_THREAD_ATTACH:
    case DLL_THREAD_DETACH:
    case DLL_PROCESS_DETACH:
        break;
    }   
    return TRUE;
}

extern "C" __declspec(dllexport) void run()
{
    MessageBoxA(NULL, "Execution happened", "Bypass", MB_OK);
}

```

## rundll32 to run dll

```bash
C:\Users\vuln>rundll32 C:\Users\vuln\Desktop\AppBypass.dll,run
```
