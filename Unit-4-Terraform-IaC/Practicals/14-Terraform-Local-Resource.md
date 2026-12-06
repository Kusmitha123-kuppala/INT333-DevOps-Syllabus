# Practical 14 — Install Terraform and Apply a Basic Configuration

## Aim
Install Terraform and create a local resource to understand the workflow before provisioning cloud infrastructure.

## Example configuration
Create `main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "course_note" {
  filename = "${path.module}/terraform-note.txt"
  content  = "Infrastructure as Code - INT333"
}
```

## Procedure
1. Install Terraform using the official instructions for your OS.
2. Check the version:

```bash
terraform version
```

3. Initialise the directory:

```bash
terraform init
```

4. Format and validate:

```bash
terraform fmt
terraform validate
```

5. Review the plan:

```bash
terraform plan
```

6. Apply:

```bash
terraform apply
```

7. Type `yes` when prompted.
8. Verify `terraform-note.txt`.
9. Clean up:

```bash
terraform destroy
```

## Result
Terraform creates and removes a local file using a declarative configuration.
