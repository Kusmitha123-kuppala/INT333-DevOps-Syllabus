# Advanced Ansible: Playbooks and Roles

A playbook is a YAML file that describes automation tasks. It can target one or more inventory groups.

Example:

```yaml
---
- name: Configure web server
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

## Roles
Roles organise automation into reusable directories, commonly containing:
- `tasks/`
- `handlers/`
- `templates/`
- `files/`
- `vars/`
- `defaults/`
- `meta/`

A role makes it easier to reuse the same configuration across multiple playbooks and environments.
