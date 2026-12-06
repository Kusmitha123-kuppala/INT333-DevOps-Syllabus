# Introduction to Ansible

Ansible is an automation tool used for configuration management, application deployment and orchestration. It is commonly used to manage Linux servers over SSH.

## How Ansible works
Ansible is generally agentless: managed nodes do not need a continuously running Ansible agent. The control node connects to managed nodes, transfers or runs the required modules, and collects results.

## Main components
| Component | Purpose |
|---|---|
| Control node | Machine from which Ansible commands are run |
| Managed node | Machine being configured |
| Inventory | List or groups of managed hosts |
| Module | Unit of work, such as installing a package |
| Task | A single action in a play |
| Playbook | YAML file containing one or more plays |
| Plugin | Extends Ansible behaviour |
| Role | Reusable structure for tasks, handlers, variables and files |

## Ansible and Red Hat
Ansible is closely associated with Red Hat. Ansible Core provides the automation engine, while Red Hat offers supported automation products and services.

## From shell scripts to Ansible
Shell scripts often describe a sequence of commands. Ansible playbooks describe desired tasks using modules and can provide idempotent behaviour when modules are used correctly.
