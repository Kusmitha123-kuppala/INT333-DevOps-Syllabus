# Practical 11 — Install Ansible and Create an Inventory

## Aim
Install Ansible on a control node and create an inventory for managed hosts.

## Installation
Use the official installation guide for the control node's OS and Python environment:
[Ansible installation guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

Verify:

```bash
ansible --version
```

## Create inventory
Create `inventory.ini`:

```ini
[local]
localhost ansible_connection=local
```

## Test
```bash
ansible all -i inventory.ini -m ping
```

For remote Linux VMs, add their IP/hostname and SSH user to the inventory, then verify SSH access before running Ansible.

## Result
Ansible is installed and can execute a basic module against the inventory.
