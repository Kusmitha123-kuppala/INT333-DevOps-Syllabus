# Advanced Ansible Setup

No separate Ansible installation is required for advanced features such as playbooks, roles, handlers, tags and variables. They are part of the Ansible automation workflow.

## Check installed components
```bash
ansible --version
ansible-galaxy --version
ansible-playbook --version
```

## Create a project structure
```text
ansible-lab/
├── inventory.ini
├── playbooks/
│   └── site.yml
└── roles/
```

## Optional role skeleton
```bash
ansible-galaxy role init roles/webserver
```

## AWS requirements
For AWS deployment, configure AWS credentials securely and install any required Ansible collection or Python dependency specified by the module documentation. Do not put credentials in the repository.
