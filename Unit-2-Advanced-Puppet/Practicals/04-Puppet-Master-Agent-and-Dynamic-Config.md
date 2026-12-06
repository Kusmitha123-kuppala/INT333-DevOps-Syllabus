# Practical 5 and 6 — Puppet Server-Agent and Dynamic Configuration

## Aim
Connect a Puppet Agent to a Puppet Server and use facts/templates for node-specific configuration.

## Basic procedure
1. Create two Linux VMs on a network where they can reach each other.
2. Assign stable hostnames and ensure DNS or `/etc/hosts` resolution works.
3. Install Puppet Server on the server VM and Puppet Agent on the client VM using the official instructions.
4. Configure the agent's `server` setting to the Puppet Server hostname.
5. Start the server service.
6. On the agent, run:

```bash
sudo puppet agent --test
```

7. On the server, inspect pending certificate requests and sign the intended agent certificate using the supported Puppet CA command.
8. Run the agent test again and confirm that a catalogue is applied.

## Dynamic configuration idea
Use Facter values such as OS name or hostname to choose values in a manifest. Use an EPP/ERB template when generating a configuration file.

## Verification
- Agent can resolve and connect to the server.
- Certificate is signed.
- Agent run completes successfully.
- A generated file contains the expected node-specific value.

## Important
Use the exact certificate and CA commands documented for your Puppet release. Never sign unknown certificate requests on a shared or production server.
