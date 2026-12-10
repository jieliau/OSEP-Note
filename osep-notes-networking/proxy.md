# Proxy

When dealing with proxy servers, we have to make sure our payload is proxy-aware. We could use the following command to see what options available in metasploit

```bash
$ msfvenom -p windows/x64/meterpreter/reverse_https --list-options
```

We could also host our C2 server in a cloud service or Content Delivery Network

* cloudfront.net
* wordpress.com
* azurewebsites.net

We might need to make sure the user-agent setting in our payload is permitted by the proxy. Go to useragentstring.com to check various user-agent settings
