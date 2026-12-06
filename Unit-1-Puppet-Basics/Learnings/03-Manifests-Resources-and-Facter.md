# Manifests, Resources and Facter

A Puppet manifest is a file containing resource declarations. The usual file extension is `.pp`.

Example:

```puppet
file { '/tmp/devops-note.txt':
  ensure  => file,
  content => 'Created using Puppet',
}
```

The resource type is `file`, the resource title is the path, and the attributes describe the required state.

## Common resource types
- `package`: install or remove software packages.
- `service`: manage system services.
- `file`: manage files and directories.
- `user`: manage user accounts.
- `group`: manage groups.
- `exec`: run a command when required; use carefully because native resource types are usually preferable.

## Facter
Facter collects facts about the node. Facts can be used to make manifests dynamic, for example by selecting a package name based on the operating system.

Useful commands:

```bash
facter
facter os
facter networking
```

## Templates
Templates are useful when a configuration file needs values that vary between machines. Puppet commonly uses EPP (`.epp`) templates or ERB templates, depending on the Puppet version and project.

## Idempotency
A configuration-management operation is idempotent when applying it repeatedly leaves the system in the same desired state rather than creating repeated changes.
