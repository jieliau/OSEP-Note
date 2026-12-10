# Enumeration

## Ansible Inventory

```bash
# Ansible nodes
/etc/ansible/hosts

# Ansible configuration
/etc/ansible/
```

### Ad-Hoc Command

If we find node hosts in _/etc/ansible/hosts_, Ww can also run ad-hoc command to enumerate&#x20;

```bash
$ ansible victims -a "whoami"
...
linuxvictim | CHANGED | rc=0 >>
ansibleadm

# We can use --become to change user, if we don't specify, use root by default
$ ansible victims -a "whoami" --become
...
linuxvictim | CHANGED | rc=0 >>
root
```

### Playbooks

The playbooks are stored in /opt/playbooks, we could either explore the playbooks to see if there is any stored credentials or try executing it

```bash
$ ansible-playbook getinfo.yml
```
