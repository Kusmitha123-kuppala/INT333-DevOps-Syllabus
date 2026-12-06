# DEVOPS – INT-333 - SYLLABUS

Course notes, useful commands, installation guides and lab practicals for **INT-333: DevOps / Advanced Configuration Management**.

This repository is organised according to the six units in the course syllabus. The notes are written as a working student reference, so examples can be tested and updated during lab sessions.

## Units

| Unit | Topic | Main tools |
|---|---|---|
| I | Puppet Basics | Puppet, Facter, VirtualBox |
| II | Advanced Puppet | Puppet modules, classes, templates |
| III | Nagios Monitoring | Nagios Core, Apache/Nginx, plugins |
| IV | Infrastructure as Code with Terraform | Terraform, AWS/Azure/GCP |
| V | Introduction to Ansible | Ansible, SSH, Vagrant |
| VI | Advanced Ansible | Playbooks, roles, handlers, AWS |

## Repository structure

```text
DEVOPS-INT-333/
├── README.md
├── SYLLABUS.md
├── Unit-1-Puppet-Basics/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
├── Unit-2-Advanced-Puppet/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
├── Unit-3-Nagios-Monitoring/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
├── Unit-4-Terraform-IaC/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
├── Unit-5-Ansible-Basics/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
└── Unit-6-Advanced-Ansible/
    ├── Learnings/
    ├── Commands/
    ├── Practicals/
    └── Installation/
```

Each unit contains:
- **Learnings:** concepts and short explanations from the syllabus.
- **Commands:** commands used while working with the tools.
- **Practicals:** lab steps, sample files and verification points.
- **Installation:** setup instructions where the unit requires a tool or environment. Some setup guides are shared between units; the relevant unit links to them.

## Suggested way to use this repository

1. Read the learning notes for the topic.
2. Check the commands before starting the lab.
3. Follow the practical in a virtual machine or a test environment.
4. Add your own screenshots, outputs and observations where useful.
5. Update tool versions and commands if your lab environment differs.

## Lab safety

- Prefer a VirtualBox VM or another isolated test machine for system-level experiments.
- Commands using `sudo`, package managers, firewall rules or service restarts can change the machine. Read them before running.
- Do not commit passwords, SSH private keys, cloud access keys, tokens or real host details.
- Run `terraform plan` and review the proposed changes before `terraform apply`.
- Destroy cloud resources after a lab when they are no longer needed.
- Commands and package names can differ between Ubuntu/Debian and RHEL-based distributions.

## Course outcomes

- **CO4:** Understand and implement infrastructure automation using Terraform.
- **CO5:** Describe the fundamentals of Ansible and its installation process.
- **CO6:** Construct Ansible playbooks to automate multiple system administration tasks.

## References

1. *Mastering Puppet 5* — Ryan Russell-Yates, Packt Publishing.
2. *Ansible for DevOps: Server and Configuration Management for Humans* — Jeff Geerling.
3. *Learning Nagios* — Wojciech Kocjan.

Official documentation is also useful because installation steps and supported versions change over time:
- [Puppet documentation](https://www.puppet.com/docs)
- [Nagios Core documentation](https://www.nagios.org/documentation/)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Ansible documentation](https://docs.ansible.com/)
