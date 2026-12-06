# Terraform Configuration, Dependencies and State

Terraform configuration is commonly written in HashiCorp Configuration Language (HCL), using `.tf` files.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0"
}

resource "local_file" "example" {
  filename = "${path.module}/hello.txt"
  content  = "Created using Terraform"
}
```

This example uses the local provider and does not create cloud infrastructure.

## Dependencies
Terraform builds a dependency graph. If one resource references another resource's attribute, Terraform can infer the dependency. `depends_on` can be used when an explicit dependency is required.

## State
Terraform state maps configuration resources to real objects. It is important for planning future changes.

Important practices:
- Do not manually edit state files unless following a documented recovery procedure.
- Do not commit sensitive state files to a public repository.
- Use remote state and locking for shared team environments where supported.
- Back up state and restrict access.

## Modules and workspaces
Modules help reuse infrastructure patterns. Workspaces provide separate state instances, but they are not a replacement for strong environment isolation or separate credentials/accounts.
