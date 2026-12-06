# Puppet Installation Overview

Puppet installation depends on the Linux distribution, CPU architecture and Puppet release. Use the official installation instructions rather than downloading an arbitrary package.

## Before installation
```bash
cat /etc/os-release
uname -m
```

## General approach
1. Select the correct Puppet platform and release from the official Puppet installation documentation.
2. Configure the official package repository if the instructions require it.
3. Refresh the package index.
4. Install the Puppet agent or the Puppet Server package according to the lab topology.
5. Verify the installation:

```bash
puppet --version
```

## Ubuntu/Debian package commands
```bash
sudo apt update
sudo apt install <package-name>
```

## RHEL/Fedora family package commands
```bash
sudo dnf install <package-name>
```

The package name and repository setup are release-specific. Do not assume that the same command installs both Puppet Server and Puppet Agent.

## References
- [Puppet installation documentation](https://www.puppet.com/docs/puppet/8/installing_and_upgrading.html)
- [Puppet platform support](https://www.puppet.com/docs)
