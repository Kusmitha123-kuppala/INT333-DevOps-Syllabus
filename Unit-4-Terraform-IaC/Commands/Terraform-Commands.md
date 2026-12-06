# Terraform Commands

| Command | Purpose |
|---|---|
| `terraform version` | Display installed version |
| `terraform init` | Initialise working directory and providers |
| `terraform fmt` | Format configuration files |
| `terraform validate` | Check configuration validity |
| `terraform plan` | Preview proposed changes |
| `terraform apply` | Apply planned changes |
| `terraform show` | Display current state or plan |
| `terraform state list` | List tracked resources |
| `terraform output` | Display outputs |
| `terraform providers` | Show provider requirements |
| `terraform workspace list` | List workspaces |
| `terraform workspace new dev` | Create a workspace |
| `terraform destroy` | Destroy managed resources |

Use `terraform plan` before `apply`. Never run `destroy` against a shared or production environment without explicit approval.
