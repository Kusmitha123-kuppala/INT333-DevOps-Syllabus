# Practical 12 — Write and Execute an Ansible Playbook

## Aim
Automate package installation and service configuration using a playbook.

## Inventory
`inventory.ini`:

```ini
[web]
192.168.56.11 ansible_user=ubuntu
```

## Playbook
`webserver.yml`:

```yaml
---
- name: Install and start web server
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

## Run
```bash
ansible-playbook -i inventory.ini webserver.yml --syntax-check
ansible-playbook -i inventory.ini webserver.yml
```

## Verify
Open the managed host's web endpoint or run an HTTP check from a machine that can reach it.

## Result
The playbook installs Nginx and ensures that its service is running and enabled.
