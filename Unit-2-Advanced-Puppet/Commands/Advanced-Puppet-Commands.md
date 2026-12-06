# Advanced Puppet Commands

| Command | Purpose |
|---|---|
| `puppet apply site.pp` | Apply a manifest locally |
| `puppet apply --noop site.pp` | Preview resource changes |
| `puppet parser validate site.pp` | Validate syntax |
| `puppet module list` | List installed modules |
| `puppet module install puppetlabs-stdlib` | Install a module |
| `puppet module generate username-module` | Generate a module skeleton |
| `puppet resource package nginx` | Inspect package resource |
| `puppet agent --test` | Trigger an agent run |
| `puppet config print server` | Display configured server setting |
| `puppet config print confdir` | Display Puppet configuration directory |

Use `puppet help` and the documentation for commands supported by your installed version.
