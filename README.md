# 🚀 INT-333 | DevOps & Advanced Configuration Management

### From Understanding Infrastructure to Automating It.

Welcome to my **INT-333 DevOps Learning Repository**!

This repository is my hands-on learning space for exploring how modern infrastructure is built, configured, automated and monitored. Instead of limiting my learning to theoretical concepts, I am documenting the commands I use, configurations I create, practicals I perform, errors I encounter and solutions I discover throughout the course.

My goal is to understand not just *what a DevOps tool does*, but also **why it is used, how it works internally, and where it fits into real-world infrastructure and software deployment workflows.**

Throughout these six units, I explore configuration management, infrastructure monitoring, Infrastructure as Code (IaC), and automation using industry-relevant tools.

---

## 📚 Course Roadmap

| Unit | Learning Area | Tools & Technologies |
|---|---|---|
| I | Puppet Basics | Puppet, Facter, VirtualBox |
| II | Advanced Puppet | Puppet Modules, Classes, Templates |
| III | Infrastructure Monitoring | Nagios Core, Apache, Nginx, Plugins |
| IV | Infrastructure as Code | Terraform, AWS, Azure, GCP |
| V | Introduction to Ansible | Ansible, SSH, Vagrant |
| VI | Advanced Ansible | Playbooks, Roles, Handlers, AWS |

## 📂 Repository Structure

```text
DEVOPS-INT-333/
│
├── README.md
├── SYLLABUS.md
│
├── Unit-1-Puppet-Basics/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
│
├── Unit-2-Advanced-Puppet/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
│
├── Unit-3-Nagios-Monitoring/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
│
├── Unit-4-Terraform-IaC/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
│
├── Unit-5-Ansible-Basics/
│   ├── Learnings/
│   ├── Commands/
│   ├── Practicals/
│   └── Installation/
│
└── Unit-6-Advanced-Ansible/
    ├── Learnings/
    ├── Commands/
    ├── Practicals/
    └── Installation/
```

## 🛠️ What You Will Find Here

Every unit is organised into four sections to make learning, practising and revising easier.

- **Learnings:** Core concepts, technical explanations, architecture and important terminology.
- **Commands:** Frequently used Linux commands, tool-specific commands and configuration instructions.
- **Practicals:** Step-by-step lab exercises, configuration files, implementation procedures and verification results.
- **Installation:** Environment setup, prerequisites, installation procedures and troubleshooting instructions.

This structure is intended to make the repository useful beyond the classroom, especially when revisiting a concept or reproducing a practical.

## 🎯 My Learning Approach

I follow a practical-first approach throughout this repository:

1. **Understand:** Start with the concept, its purpose and the problem it solves.
2. **Set Up:** Configure the required tools and development environment.
3. **Implement:** Execute commands, create configuration files and perform lab exercises.
4. **Verify:** Check outputs, service status, configurations and expected behaviour.
5. **Troubleshoot:** Document errors, understand their causes and record solutions.
6. **Document:** Maintain notes, useful commands, screenshots and practical observations.

The objective is to build an understanding that goes beyond memorising commands.

## 🔐 Lab Practices & Safety

Infrastructure experiments can affect machines, networks and cloud resources. I follow these precautions while working:

- Perform system-level experiments inside VirtualBox VMs or isolated test environments whenever possible.
- Understand commands before executing those involving `sudo`, package managers, firewall rules or service restarts.
- Never upload passwords, SSH private keys, cloud credentials, API tokens or confidential infrastructure details.
- Review the output of `terraform plan` before executing `terraform apply`.
- Clean up unused cloud resources after completing experiments to avoid unnecessary charges.
- Verify operating system compatibility because package names and commands may differ between Ubuntu/Debian and RHEL-based distributions.

## 🎓 Course Outcomes

This repository supports the following course outcomes:

- **CO4:** Understand and implement infrastructure automation using Terraform.
- **CO5:** Describe the fundamentals of Ansible and its installation process.
- **CO6:** Construct Ansible playbooks to automate multiple system administration tasks.

## 📖 Learning Resources & References

### Books

1. *Mastering Puppet 5* — Ryan Russell-Yates, Packt Publishing.
2. *Ansible for DevOps: Server and Configuration Management for Humans* — Jeff Geerling.
3. *Learning Nagios* — Wojciech Kocjan.

### Official Documentation

- [Puppet Documentation](https://www.puppet.com/docs)
- [Nagios Core Documentation](https://www.nagios.org/documentation/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Ansible Documentation](https://docs.ansible.com/)

## 💡 Beyond the Syllabus

I see DevOps as more than a collection of tools or commands. It is about making infrastructure reliable, repeatable, manageable and scalable.

This repository represents my progress in understanding those principles through implementation, experimentation and continuous documentation.

**Learn it. Build it. Break it. Fix it. Document it.**

---

*INT-333 | DevOps & Advanced Configuration Management*  
*Personal Learning Repository | Hands-on Practice & Technical Documentation*
