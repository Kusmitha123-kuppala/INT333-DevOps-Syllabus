# Inventory and SSH

An inventory tells Ansible which machines it can manage. It can be written in INI or YAML format.

Example INI inventory:

```ini
[web]
192.168.56.11
192.168.56.12

[database]
192.168.56.20
```

Example with connection details:

```ini
[web]
web1 ansible_host=192.168.56.11 ansible_user=ubuntu
```

Ansible commonly uses SSH for Linux managed nodes. The control node must be able to resolve and connect to the target, and the SSH user must have suitable permissions.

## Vagrant
Vagrant helps create and manage reproducible development VMs. It can be used to prepare local machines for Ansible practice without using cloud infrastructure.
