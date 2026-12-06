# Ansible Installation

Ansible is installed on a control node. Managed Linux machines normally need SSH access and Python support for most modules.

## Check Python and OS
```bash
python3 --version
cat /etc/os-release
```

## Install
Follow the current official guide:
[Ansible installation guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

On Ubuntu, a package-based installation may be available through the configured repositories:

```bash
sudo apt update
sudo apt install ansible
```

The repository version may not be the latest. For a specific version, use the official recommended method.

## Verify
```bash
ansible --version
```

## SSH preparation
For remote Linux hosts, verify that SSH works before testing Ansible:

```bash
ssh username@host-address
```

Never commit private keys or passwords.
