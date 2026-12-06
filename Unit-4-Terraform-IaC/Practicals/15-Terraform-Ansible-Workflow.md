# Practical 15 — Terraform with Ansible

## Aim
Understand how Terraform and Ansible can be used together for end-to-end automation.

## Responsibilities
- Terraform: create infrastructure such as a virtual machine, network or security group.
- Ansible: connect to the machine and configure packages, services and application files.

## Workflow
1. Write Terraform configuration for a test VM or cloud instance.
2. Configure provider authentication securely.
3. Run `terraform init`, `terraform validate` and `terraform plan`.
4. Apply the configuration after reviewing the plan.
5. Obtain the instance address from a Terraform output.
6. Add the address to an Ansible inventory or generate inventory using a controlled method.
7. Run an Ansible connectivity test.
8. Execute a playbook to install and start a web server.
9. Verify the application endpoint.
10. Destroy the test infrastructure after the lab.

## Important
Do not place cloud credentials or private SSH keys in the repository. Cloud resources may incur charges.
