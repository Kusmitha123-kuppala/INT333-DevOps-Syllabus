# Ansible with AWS for Application Deployment

Ansible can configure an EC2 instance after it has been created. In a combined Terraform and Ansible workflow, Terraform usually provisions the infrastructure and Ansible configures the operating system and application.

## Typical deployment steps
1. Create an EC2 instance and network access rules.
2. Ensure SSH access is available from the control node.
3. Add the instance to an Ansible inventory.
4. Test connectivity with the `ping` module.
5. Run a playbook to install application dependencies.
6. Copy or deploy application files.
7. Configure and start the application service.
8. Verify the application through its endpoint.

## Security
- Use a restricted security group.
- Allow SSH only from a trusted source.
- Use an IAM role or secure credential method.
- Never store AWS access keys or private keys in Git.
- Remove test infrastructure after the lab.
