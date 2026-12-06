# Puppet Server and Agent Setup

This is a topology guide rather than a copy-paste installation recipe. Puppet Server and Agent packages, supported Java versions and service names vary by Puppet release.

## Lab topology
- Server VM: Puppet Server and Certificate Authority.
- Agent VM: Puppet Agent.
- Both VMs: same reachable lab network and correct time settings.

## Checklist
1. Confirm supported OS versions and architecture.
2. Install Puppet Server on the server VM from the official repository.
3. Install Puppet Agent on the client VM.
4. Configure the agent with the server's resolvable hostname.
5. Start and enable the Puppet Server service.
6. Trigger the agent's first run to generate a certificate request.
7. Review and sign the certificate on the server.
8. Run the agent again and verify the catalogue.

## Network
Puppet agent-server communication commonly uses TCP port `8140`. Allow it only where required by the lab network.

## Documentation
[Puppet Server installation and configuration](https://www.puppet.com/docs/puppet/8/server/about_server.html)
