# SSH Private Key

Once we get into one Linux machine, we could try to find any SSH private key for lateral movement

Once ew get the private key, we could either to check the following locations to see this private key is used for which machine

* _/etc/passwd_
* _\~/.ssh/known\_hosts_
* _\~/.bash\_history_

## Crach The Passphrase

We have to convert the passphrase-encrypted private key to the format that the tool can recognize

```bash
$ python3 /usr/share/john/ssh2john.py test > john.hash
```

And use John The Ripper to crack it

```bash
$ john --wordlist=/usr/share/wordlists/rockyou.txt john.hash
```
