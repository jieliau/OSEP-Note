# IDS/IPS

IDS is passive listening the traffic and check up payload. IPS is active listening the traffic and can block the malicious ones

We can adjust our C2 traffic to looks like normal, for example, use port 80 or 443. We can also specify the certificate in metasploit to look like normal

```bash
msf6 exploit(multi/handler) > set handlersslcert /home/jieliau/test.pem
```
