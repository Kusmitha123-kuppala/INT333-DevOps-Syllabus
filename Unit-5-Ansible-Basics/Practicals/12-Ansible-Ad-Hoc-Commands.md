# Practical 12 — Run Ansible Ad-hoc Commands

## Aim
Use ad-hoc commands to perform simple administration tasks on managed hosts.

## Examples
Check connectivity:

```bash
ansible all -i inventory.ini -m ping
```

Check uptime:

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

Gather system facts:

```bash
ansible all -i inventory.ini -m setup
```

Install a package on Debian/Ubuntu hosts:

```bash
ansible web -i inventory.ini -b -m apt -a "name=nginx state=present update_cache=yes"
```

Start Nginx:

```bash
ansible web -i inventory.ini -b -m service -a "name=nginx state=started enabled=yes"
```

## Result
Ad-hoc commands execute individual tasks without creating a playbook.

## Note
The `apt` module is for Debian-family systems. Use the appropriate package module for the managed host's OS.
