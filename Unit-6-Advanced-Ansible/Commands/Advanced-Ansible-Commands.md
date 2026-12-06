# Advanced Ansible Commands

| Command | Purpose |
|---|---|
| `ansible-playbook -i inventory.ini site.yml` | Run a playbook |
| `ansible-playbook -i inventory.ini site.yml --syntax-check` | Check YAML/playbook syntax |
| `ansible-playbook -i inventory.ini site.yml --list-tasks` | List tasks |
| `ansible-playbook -i inventory.ini site.yml --list-tags` | List tags |
| `ansible-playbook -i inventory.ini site.yml --tags setup` | Run selected tagged tasks |
| `ansible-playbook -i inventory.ini site.yml --check` | Check mode |
| `ansible-playbook -i inventory.ini site.yml -e "web_port=8080"` | Pass an extra variable |
| `ansible-galaxy role init my_role` | Create a role skeleton |
| `ansible-galaxy collection list` | List installed collections |
| `ansible-vault encrypt secrets.yml` | Encrypt a file |
| `ansible-vault edit secrets.yml` | Edit an encrypted file |

Check mode is not a perfect simulation for every module. Review the result and test on a disposable host.
