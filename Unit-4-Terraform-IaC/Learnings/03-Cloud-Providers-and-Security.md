# Terraform with AWS, Azure and GCP

Terraform communicates with cloud platforms through provider plugins. Each provider has its own resources, authentication methods and configuration.

## General process
1. Install Terraform.
2. Configure credentials using the provider's recommended method.
3. Declare the provider and required resources.
4. Run `terraform init`.
5. Review `terraform plan`.
6. Apply only after checking the proposed changes.
7. Verify resources in the cloud console or CLI.
8. Destroy lab resources when finished.

## Security considerations
- Do not hardcode cloud credentials in `.tf` files.
- Prefer environment variables, CLI login or a secrets manager.
- Use least-privilege permissions.
- Protect remote state because it may contain sensitive values.
- Add `.terraform/`, state files and local secret files to `.gitignore`.
- Review plans before applying.

## Terraform with Ansible
Terraform can provision infrastructure, such as a VM or EC2 instance. Ansible can then configure the operating system and deploy the application. This separates infrastructure provisioning from machine configuration.
