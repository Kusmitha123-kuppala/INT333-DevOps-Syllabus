# Practical 13 — Deploy a Sample Web Application on AWS EC2

## Aim
Use Ansible to configure an EC2 instance and deploy a simple web application.

## Requirements
- AWS account and permission to create/use an EC2 instance.
- A Linux EC2 instance.
- SSH key available on the control node.
- Security group rules that allow SSH from a trusted IP and HTTP for the demo.

## Procedure
1. Launch a small lab EC2 instance using the AWS console or Terraform.
2. Configure the SSH key and security group.
3. Add the public IP and SSH user to `inventory.ini`.
4. Test SSH and Ansible connectivity.
5. Write a playbook to install a web server.
6. Copy a sample HTML file to the web root.
7. Ensure the web service is started and enabled.
8. Open the public endpoint to verify the page.

## Example task idea
Use `ansible.builtin.copy` to copy `index.html` to the web server's document root.

## Result
The sample application is served by the EC2 instance configured through Ansible.

## Cleanup
Stop or terminate lab resources when they are no longer required. Check for attached storage and other billable resources too.
