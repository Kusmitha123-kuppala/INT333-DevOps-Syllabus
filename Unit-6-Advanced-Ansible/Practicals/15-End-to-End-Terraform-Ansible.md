# Practical 15 — End-to-End Automation with Terraform and Ansible

## Aim
Provision infrastructure using Terraform and configure it using Ansible.

## Workflow
1. Write Terraform files for the required network and compute resources.
2. Configure the provider and credentials securely.
3. Initialise and validate the Terraform directory.
4. Review `terraform plan`.
5. Apply the configuration.
6. Export the instance IP through a Terraform output.
7. Add the instance to Ansible inventory.
8. Test connectivity with `ansible ... -m ping`.
9. Run a playbook to install and configure the application.
10. Verify the application.
11. Run Terraform destroy after confirming that the resources belong to this lab.

## Division of work

| Tool | Responsibility |
|---|---|
| Terraform | Provision infrastructure |
| Ansible | Configure the provisioned machine |
| Git | Track configuration changes |

## Result
Infrastructure provisioning and machine configuration are handled by separate tools in one repeatable workflow.
