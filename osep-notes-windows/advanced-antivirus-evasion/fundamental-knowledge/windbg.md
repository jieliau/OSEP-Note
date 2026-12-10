# WinDbg

* x
  * List all function
  * _**x kernel32!write\***_
* bp
  * Setup breakpoint
  * _**bp kernel32!writefile**_
* bu
  * Unresolved breakpoint
* g
  * Continue execution after defining breakpoint
* p
  * Step through a single assembly instruction
* u
  * View the next instruction, usually RIP, use L to specify the number of instructions
  * _**u rip L5**_
* r
  * View all registers
* dd
  * Dump memory content formatted as 32-bits value
  * _**dd rsp**_
* dc
  * Dump memory content formatted as 32-bits value with ASCII representation
  * _**dc rsp**_
* dq
  * Dump memory content formatted as 64-bits value
  * _**dq rsp**_
* ed
  * Modify DWORD value
  * _**ed rsp 0**_
