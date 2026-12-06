# INT-333 | DevOps & Advanced Configuration Management | 

### Automating Infrastructure. Managing Configurations. Building Reliable Systems.

> "Don't just learn the tools. Understand the systems behind them. Build, automate, monitor, troubleshoot, and make them work."

Welcome to my **DevOps Engineering Learning Repository!**

I'm using this repository to document my journey into **DevOps, Configuration Management, Infrastructure Automation, Infrastructure as Code (IaC), and Cloud Technologies** as part of INT-333.

For me, DevOps is not simply about executing commands or learning different tools. It is about understanding how infrastructure operates behind applications, how repetitive administrative tasks can be automated, how systems are monitored, and how reliable environments are maintained.

This repository is where I connect theoretical concepts with hands-on implementation.

From managing system configurations using Puppet to monitoring services with Nagios, provisioning cloud infrastructure with Terraform, and automating deployments using Ansible, every unit introduces a different part of the modern infrastructure ecosystem.

**My objective is to understand the technology, implement it independently, troubleshoot real problems, and document the entire learning process.**

---

## 🧭 THE DEVOPS LEARNING ROADMAP

The repository follows all six units prescribed in the INT-333 syllabus.

| Unit | Domain | Core Topics | Technologies |
|---|---|---|---|
| 01 | Puppet Basics | Configuration management, Pull and Push models, Puppet architecture, Master, Agent, Facter, Manifests | Puppet, VirtualBox |
| 02 | Advanced Puppet | Modules, Classes, Functions, Templates, Dynamic configurations, Load balancing | Puppet |
| 03 | Nagios Monitoring | Continuous monitoring, Architecture, Plugins, Host and Service monitoring, Web interface | Nagios Core, Apache, Nginx |
| 04 | Infrastructure as Code | Terraform workflow, Configuration files, Resources, State, Modules, Workspaces, Cloud provisioning | Terraform, AWS, Azure, GCP |
| 05 | Introduction to Ansible | Architecture, Configuration management, Inventory, Ad-hoc commands, Vagrant integration | Ansible, SSH, Vagrant |
| 06 | Advanced Ansible | Playbooks, Roles, Handlers, Variables, Facts, Prompts, Tags, Blocks, AWS deployment | Ansible, AWS |

---

## 🏗️ REPOSITORY ARCHITECTURE

Each unit is organised into dedicated directories to keep learning materials, commands, installation procedures, and practical implementations separate.

```text
DevOps-Syllabus-Repo/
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

### What Each Directory Contains

| Directory | Contents |
|---|---|
| Learnings | Concepts, architecture, technical explanations and notes |
| Commands | Linux commands, tool-specific commands and syntax references |
| Practicals | Lab exercises, configuration files, implementation steps and verification |
| Installation | Prerequisites, environment setup, installation and troubleshooting |

---

## 🔬 HANDS-ON PRACTICALS | 15 EXPERIMENTS

The practical section follows the experiments prescribed in the INT-333 syllabus.

### 01. Virtualization & Environment Setup

- Install and configure Oracle VirtualBox.
- Import Puppet and Ansible learning virtual machines.

### 02. Puppet Configuration Management

- Install Puppet and perform initial configuration.
- Develop and apply Puppet manifests.
- Create and deploy custom Puppet modules.
- Configure Puppet Master-Agent architecture.
- Test communication and certificate exchange.
- Implement dynamic resource management using facts and templates.

### 03. Nagios Infrastructure Monitoring

- Install and configure Nagios Core on CentOS/Ubuntu.
- Configure basic host and service monitoring.
- Develop custom Nagios plugins using Bash or Python.
- Monitor Apache/Nginx web server status, services, and logs.
- Use the Nagios web interface to manage hosts, services, comments, and alerts.

### 04. Ansible Automation

- Install and configure Ansible.
- Create inventory files and execute ad-hoc commands.
- Write and execute Ansible playbooks.
- Automate package installation and service configuration.

### 05. Cloud Deployment & Infrastructure Automation

- Deploy a sample web application using Ansible on AWS EC2.
- Install and configure Terraform.
- Write Terraform configuration files to provision cloud infrastructure.
- Integrate Terraform with Ansible for end-to-end infrastructure provisioning and configuration.

---

## ⚙️ TECHNOLOGIES & ENGINEERING CONCEPTS

These are the major technologies and engineering concepts covered in this repository.

### Configuration Management

**Puppet**

- Configuration management fundamentals
- Pull and Push architectures
- Puppet Master and Agent
- Facter and system facts
- Manifests, resources, modules and templates
- Classes, functions and dynamic configurations

### Infrastructure Monitoring

**Nagios Core**

- Continuous monitoring concepts
- Monitoring architecture
- Plugins and monitoring checks
- Soft and Hard states
- Host and service monitoring
- Web-based monitoring interface
- Custom monitoring plugins

### Infrastructure as Code

**Terraform**

- Declarative infrastructure configuration
- Terraform architecture and workflow
- Providers, resources and dependencies
- Terraform state management
- Modules and workspaces
- AWS, Azure and GCP provisioning
- Terraform and Ansible integration
- Infrastructure security and best practices

### Configuration Automation

**Ansible**

- Agentless architecture
- Inventory management
- Ad-hoc commands
- Playbooks and YAML structure
- Roles and handlers
- Variables and facts
- Prompts, tags and blocks
- Vagrant integration
- AWS application deployment

---

## 🎯 MY LEARNING METHODOLOGY

I follow a practical engineering workflow instead of treating each topic as something to memorise for examinations.

| Stage | Approach |
|---|---|
| 01. Understand | Study the concept, architecture and real-world problem |
| 02. Prepare | Install tools and configure the environment |
| 03. Implement | Execute commands and develop configuration files |
| 04. Validate | Verify outputs, services and expected behaviour |
| 05. Troubleshoot | Identify errors and understand their root causes |
| 06. Document | Record implementation, commands, errors and solutions |

My focus is on understanding why a configuration works, what happens internally, and how to debug it when something goes wrong.

---

## 🎓 COURSE OUTCOMES

The INT-333 course defines six learning outcomes:

- **CO1:** Understand the basics of Puppet.
- **CO2:** Demonstrate configuration management skills using Puppet.
- **CO3:** Learn how to install and configure Nagios for continuous monitoring.
- **CO4:** Understand and implement infrastructure automation using Terraform.
- **CO5:** Describe the fundamentals of Ansible and its installation process.
- **CO6:** Construct Ansible playbooks to automate multiple system administration tasks.

---

## 🔐 INFRASTRUCTURE & LAB SAFETY

Infrastructure experiments can affect operating systems, networks, and cloud resources. I follow these practices:

- Prefer isolated VirtualBox virtual machines for system-level experiments.
- Review commands before executing operations involving `sudo`, firewalls, packages, or service restarts.
- Never commit passwords, SSH private keys, cloud access keys, API tokens, or confidential host information.
- Review `terraform plan` before running `terraform apply`.
- Clean up unused cloud resources to prevent unnecessary billing.
- Verify operating system compatibility before following installation instructions.
- Use test environments before experimenting with production infrastructure.

---

## 📚 REFERENCES & LEARNING RESOURCES

### Books

1. *Mastering Puppet 5* — Ryan Russell-Yates, Packt Publishing.
2. *Ansible for DevOps: Server and Configuration Management for Humans* — Jeff Geerling.
3. *Learning Nagios* — Wojciech Kocjan.

### Official Documentation

- [Puppet Documentation](https://www.puppet.com/docs)
- [Nagios Core Documentation](https://www.nagios.org/documentation/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Ansible Documentation](https://docs.ansible.com/)

---

## 🚀 BEYOND THE COURSE

My goal is to move beyond understanding individual DevOps tools and learn how they work together to support modern infrastructure.

Imagine an infrastructure workflow where Terraform provisions the required cloud resources, Ansible configures the machines and deploys applications, Puppet maintains configuration consistency, and Nagios continuously monitors system health.

Understanding how these technologies complement one another is what makes infrastructure engineering interesting to me.

This repository is a record of that learning process — the concepts I explore, the systems I configure, the practicals I complete, and the problems I learn to solve.

**BUILD. AUTOMATE. MONITOR. TROUBLESHOOT. IMPROVE.**

---

**Course:** INT-333 – DevOps & Advanced Configuration Management  
**Academic Session:** 2026–27  
**Repository Type:** Personal Learning & Practical Documentation  
**Focused Areas: Configuration Management | Infrastructure Automation | IaC | Monitoring | Cloud Technologies..

BY
~Kusmitha | 12315122 | section: K3O2313 | 

Under the guidance of : Manpreet Kaur Mam(UID: 31602).

