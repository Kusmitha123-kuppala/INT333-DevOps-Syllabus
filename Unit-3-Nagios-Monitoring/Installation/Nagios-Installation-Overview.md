# Nagios Core Installation Overview

Nagios can be installed from distribution packages or compiled from source. The exact method depends on the Linux distribution and Nagios release.

## Identify the OS
```bash
cat /etc/os-release
```

## Package manager examples
Ubuntu/Debian:
```bash
sudo apt update
apt search nagios
```

RHEL-family:
```bash
sudo dnf search nagios
```

Package availability and names differ between repositories. Check whether the package installs Nagios Core, plugins, or only related components.

## Source installation
A source installation generally involves:
1. Installing compiler and library prerequisites.
2. Downloading the official Nagios Core source release.
3. Extracting the source archive.
4. Running the configure/build/install steps from that release's guide.
5. Installing plugins.
6. Configuring the web server and CGI access.
7. Validating the configuration and starting services.

## Official guide
[Nagios Core documentation](https://www.nagios.org/documentation/)
