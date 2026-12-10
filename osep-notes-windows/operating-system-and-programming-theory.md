# Operating System and Programming Theory

## OPCODES

* Opcode is the binary value which the CPU maps to specific action
* Code from low-level language, like C and C++ is converted to opcodes through the compilation process
* Application written in low-level languages must perform their own memory management, this is also referred to as <mark style="color:red;">**unmanaged code**</mark>

## BYTECODE

* Compiled from Java and C#
* Processed by an installed virtual machine&#x20;
* Java: JVM, which is part of the JRE
* C#: CLR (Common Language Runtime), which is part of the .NET framework

## JIT (Just-In-Time)

* Web browser typically executes code from scripting languages
* When repetitive tasks, a technique called just-in-time compilation is employed where the script is compiled directly into native code
* Code produced by high-level languages that use a virtual machine for execution is known as <mark style="color:red;">**managed code**</mark>

## Windows on Windows (WOW64)

* Allows 64-bits Windows to execute 32-bits applications
* WOW64 utilizes 4 64-bits libraries, <mark style="color:red;">**Ntdll.dll**</mark>, <mark style="color:red;">**Wow64.dll**</mark>, <mark style="color:red;">**Wow64Win.dll**</mark> and <mark style="color:red;">**Wow64Cpu.dll**</mark>
* On 64-bits Windows:&#x20;
  * 64-bits applications and dll are at <mark style="color:red;">**C:\Windows\System32**</mark>
  * 32-bits applications and dll are at <mark style="color:red;">**C:\Windows\SysWOW64**</mark>

## Win32 API

* A: ASCII
* U: Unicode
* W: Wide char&#x20;
