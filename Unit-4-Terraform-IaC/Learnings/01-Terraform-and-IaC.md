# Terraform and Infrastructure as Code

Infrastructure as Code (IaC) means defining infrastructure through files instead of creating every resource manually through a web console.

Terraform is an IaC tool by HashiCorp. It uses configuration files to describe resources and works with providers such as AWS, Azure and Google Cloud.

## Benefits
- Infrastructure setup can be repeated.
- Changes can be reviewed before applying.
- Configuration can be stored in Git.
- Dependencies between resources can be represented.
- The same approach can be used across different environments.

## Important terms
| Term | Meaning |
|---|---|
| Provider | Plugin that communicates with a platform/API |
| Resource | Infrastructure object Terraform manages |
| Data source | Reads information about an existing object |
| Variable | Input value for a configuration |
| Output | Value displayed or exposed after an operation |
| State | Terraform's record of managed infrastructure |
| Module | Reusable group of Terraform configuration |
| Workspace | Separate state instance for a configuration |

## Typical workflow
`init → validate → plan → apply`

`destroy` removes managed infrastructure and must be used carefully.
