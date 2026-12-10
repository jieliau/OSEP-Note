# Intel Architecture

32-bits Windows allocate 2GB memory space to application, 64-bits Windows support 128TB

* 32-bits and 64-bits are heavily use of data areas like the **stack** or the **heap** and both use CPU registers
  * Stack
    * Store the content of variables that are of static size and limited scope
  * Heap
    * Used for dynamic memory allocation and long-runtime persistent memory
* All data is stored either in memory or in the CPU register
* 32-bits Registers
  * _**EAX**_, _**EBX**_, _**ECX**_, _**EDX**_, _**ESI**_, _**EDI**_, _**EBP**_, _**ESP**_, _**EIP**_
* 64-bits Registers
  * _**RAX**_, _**RBX**_, _**RCX**_, _**RDX**_, _**RSI**_, _**RDI**_, _**RBP**_, _**RSP**_, _**RIP**_, _**R8**_, _**R9**_, _**R10**_, _**R11**_, _**R12**_, _**R13**_, _**R14**_, _**R15**_
* _**EIP**_/_**RIP**_
  * The address of the assembly instruction to be executed by the CPU
* _**ESP**_/_**RSP**_
  * The memory address of the top of the stack
* Instructions
  * _**call**_
    * Transfer program execution to the address of the function and places the address to execute once the function is complete on the top of the stack where _**ESP**_/_**RSP**_ is pointing
  * _**ret**_
    * Fetch the return address from the stack and restore it to _**EIP**_/_**RIP**_
  * _**cmp**_ / _**test**_
    * Compare and jump
  * _**jump**_
    * Jump to another section of code
