# Ansible Basic Commands

| Command | Purpose |
|---|---|
| `ansible --version` | Check Ansible version |
| `ansible-inventory --list -i inventory.ini` | Display inventory |
| `ansible all -i inventory.ini --list-hosts` | List matched hosts |
| `ansible all -i inventory.ini -m ping` | Test connectivity |
| `ansible web -i inventory.ini -m command -a "uptime"` | Run a command on web group |
| `ansible all -i inventory.ini -m setup` | Gather facts |
| `ansible-playbook -i inventory.ini site.yml --syntax-check` | Check playbook syntax |
| `ansible-playbook -i inventory.ini site.yml --check` | Run in check mode where supported |
| `ansible-config dump --only-changed` | Show changed configuration settings |

Use `-i` to specify an inventory file. For privileged tasks, configure `become` in the playbook or use the appropriate command-line option.
