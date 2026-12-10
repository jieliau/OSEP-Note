# Playbooks to Store Credentials

Sometimes you might be able to find the clear password stored into the playbook

```yaml
- name: Write a file as offsec
  hosts: all
  gather_facts: true
  become: yes
  become_user: offsec
  vars:
    ansible_become_pass: lab
    tasks:
      - copy:
        content: "This is my offsec content"
        dest: "/home/offsec/written_by_ansible.txt"
        mode: 0644
        owner: offsec
        group: offsec
```

Anisble has the new feature which called Ansible Vault. If you got following in the playbook, we could use Python ansible2john.py, and brute force it

```bash
# The playbook content to indicate ansbible vault is in place
ansible_become_pass: !vault |
$ANSIBLE_VAULT;1.1;AES256 39363631613935326235383232616639613231303638653761666165336131313965663033313232 3736626166356263323964366533656633313230323964300a323838373031393362316534343863 36623435623638373636626237333163336263623737383532663763613534313134643730643532
3132313130313534300a383762366333303666363165383962356335383662643765313832663238

# To use ansible2john to convert the format
$ python3 /usr/share/john/ansible2john.py ./test.yml

# To use hashcat to crack the vault password
$ hashcat testhash.txt --force --hash-type=16900 /usr/share/wordlists/rockyou.txt

# Go back to controller to use ansible-vault to get the real password for the nodes
$ cat pw.txt
$ANSIBLE_VAULT;1.1;AES256 39363631613935326235383232616639613231303638653761666165336131313965663033313232 3736626166356263323964366533656633313230323964300a323838373031393362316534343863 36623435623638373636626237333163336263623737383532663763613534313134643730643532 3132313130313534300a383762366333303666363165383962356335383662643765313832663238

$ cat pw.txt | ansible-vault decrypt
Vault password: # Input the vault password cracked by hashcat
lab
Decryption successful
```
