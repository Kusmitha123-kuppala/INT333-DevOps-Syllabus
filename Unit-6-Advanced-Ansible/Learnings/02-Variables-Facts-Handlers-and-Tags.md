# Variables, Facts, Handlers, Tags and Blocks

## Variables
Variables store values that can be reused in playbooks. They can be defined in playbooks, inventory, group/host variable files, roles and other supported locations.

## Facts
Facts are system details gathered from managed nodes, such as OS family, IP address and memory. They can be viewed with the `setup` module.

## Handlers
Handlers are tasks that normally run only when notified by another task. They are useful for restarting or reloading a service only after a configuration change.

## Tags
Tags allow selected tasks or plays to be run without executing the complete playbook.

## Blocks
Blocks group tasks and can be used with conditions, privilege settings and error handling directives such as `rescue` and `always`.

## Prompts and environment variables
Playbooks can ask for input using `vars_prompt`. Environment variables can provide configuration to a process, but secrets should be handled with a secure method such as Ansible Vault or an approved secret manager.
