# Ansible

## Show all available facts
```
ansible -m setup <hostname>
```

## Create new Ansible Playbook:
```
ansible-galaxy init <playbook-name> --force
```
## Inventory file:
_inventory_
```
[servers]
cloud.example.com ansible_ssh_user=root
```

## Dependecy file:
_requirements.yml_ 
```
---

- src: willshersystems.sshd
- src: JasonGiedymin.docker
```

Download: ```ansible-galaxy install --roles-path /<paht to roles>/ --role-file requirements.yml --force```

## Playbook file:
_playbook.yml_
```
---
- hosts: cloud.example.com
  # gather_facts: False # <- disables gather facts
  roles:
    - { role: common }
    - { role: willshersystems.sshd, sshd_skip_default: false, sshd_PermitRootLogin: without-password, sshd_PasswordAuthentication: no }
```
Run: ```ansible-playbook --inventory-file=<path to inventory file> playbook.yml```