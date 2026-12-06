# Introduction to Puppet

Puppet is a configuration-management tool used to automate the setup and maintenance of servers. It can manage packages, files, users, services and other system resources.

## Why Puppet?
- Keeps configurations consistent across machines.
- Reduces repetitive administration work.
- Helps detect and correct configuration drift.
- Allows configurations to be stored as code and reused.

## Main components

| Component | Purpose |
|---|---|
| Puppet Server (often called master in older material) | Stores and compiles configuration catalogues for agents. |
| Puppet Agent | Runs on a managed node and applies its catalogue. |
| Manifest | A file containing Puppet code, commonly ending in `.pp`. |
| Resource | A declaration describing a system item and its desired state. |
| Facter | Collects system information such as OS, hostname and IP details. |
| Certificate Authority (CA) | Issues and signs certificates used to establish trusted communication. |
| Template | Generates configuration files using fixed text and dynamic values. |
| File resource | Manages file content, ownership, permissions or presence. |

## Basic agent-server workflow
1. The agent gathers facts about its machine.
2. The agent contacts the Puppet Server over an encrypted connection.
3. The server compiles a catalogue for that agent.
4. The agent receives and applies the catalogue.
5. The agent reports the result.

Puppet commonly uses TLS certificates to authenticate agent-server communication. The first connection normally requires the agent certificate to be signed by the CA.

## Puppet in isolation
For learning, `puppet apply` can apply a manifest locally without setting up a separate server and agent. This is useful for testing small manifests in a VM.
