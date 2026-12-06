# Puppet Commands

> Run these in a Linux lab VM with Puppet installed. Some commands require `sudo`.

| Command | Use |
|---|---|
| `puppet --version` | Check Puppet version |
| `puppet help` | List help topics |
| `puppet resource service` | Inspect service resources |
| `puppet resource package` | Inspect package resources |
| `puppet apply site.pp` | Apply a local manifest |
| `puppet apply --noop site.pp` | Preview changes without applying them |
| `puppet parser validate site.pp` | Validate manifest syntax |
| `facter` | Display available facts |
| `facter os.name` | Display OS name fact |
| `puppet agent --test` | Run an agent check-in and apply catalogue |
| `puppet ssl bootstrap` | Start certificate bootstrap on supported versions |

## Notes
- `--noop` is useful before applying a change.
- `puppet agent --test` requires a configured Puppet Server.
- Command options can vary by Puppet release. Check `puppet help <subcommand>` when needed.
