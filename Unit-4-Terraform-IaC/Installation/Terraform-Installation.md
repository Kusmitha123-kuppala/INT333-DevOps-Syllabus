# Terraform Installation

Use the official HashiCorp installation page because package repository instructions vary by operating system.

## Verify system
```bash
uname -m
cat /etc/os-release
```

## Install
Follow the instructions for your OS at:
[Install Terraform](https://developer.hashicorp.com/terraform/install)

After installation:

```bash
terraform version
```

## Create a working directory
```bash
mkdir terraform-lab
cd terraform-lab
```

Create a `.tf` file and start with:

```bash
terraform init
terraform validate
```

## Git ignore
Do not commit local Terraform working data or state:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
!example.tfvars
crash.log
```

Review the ignore rules before committing. Some teams intentionally version non-secret example variable files.
