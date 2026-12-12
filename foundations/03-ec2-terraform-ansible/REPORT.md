# Lab 3 — One EC2 server with Terraform and Ansible

[Lab guide](LAB.md)

**Date:** 19 November 2026 · **Environment:** macOS, Terraform, Ansible, AWS `eu-central-1`

## Objective

Build and tear down a small web app on AWS by typing the Terraform and Ansible commands myself: Terraform creates the network and the server, and Ansible installs Nginx and publishes the page.

## Architecture

| Runs on my Mac | Created on AWS |
|---|---|
| Terraform and Ansible | One VPC, subnet, internet gateway, and route |
| SSH private key (`~/.ssh/aws-lab1-key`) | One EC2 key pair (public key only) |
| `main.tf`, `inventory.ini`, `ansible.cfg`, `playbook.yml` | One EC2 `t3.micro` server and a security group |
| The HTML page | Nginx serving the page |

## Implementation

1. Created an Ed25519 key pair locally; Terraform uploads only the `.pub` key.
2. Set my public IP as `/32` for SSH in a local `terraform.tfvars`.
3. Ran `terraform init`, `fmt`, `validate`, `plan`, and `apply`, then read the outputs.
4. Wrote the inventory from the Terraform output, verified the server's host key, and connected once with SSH.
5. Ran the playbook to install Nginx and publish the page.

```bash
terraform init && terraform fmt && terraform validate
terraform plan
terraform apply
printf '[web]\nweb1 ansible_host=%s ansible_user=ec2-user\n' "$(terraform output -raw public_ip)" > ../ansible/inventory.ini
ansible web -m ansible.builtin.ping --private-key ~/.ssh/aws-lab1-key
ansible-playbook playbook.yml --private-key ~/.ssh/aws-lab1-key
curl "$(terraform -chdir=../terraform output -raw website_url)"
terraform destroy
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Ansible play | `web1 : ok=4 changed=3 unreachable=0 failed=0`. | `AWS_terraform_ansible_terminal.png` |
| HTTP check | `curl` on the Terraform `website_url` output returned the “AWS Lab 1 is running!” page. | `AWS_terraform_ansible_terminal.png` |
| Browser | The page opened in the browser and the click counter worked. | `websiterun.png` |

## Errors and troubleshooting

No errors were recorded. The guide's checks I followed: run Terraform from the `terraform/` folder, create the SSH key before `apply`, and update the `/32` rule if my public IP changes.

## Security considerations

- SSH was allowed only from my `/32` address; the private key never left my machine.
- I verified the host key before accepting it, instead of disabling host key checking.
- Terraform state and the private key were not committed to Git.

## Lessons learned

- Terraform output can feed Ansible directly, so the server address is never typed by hand.
- Terraform owns the infrastructure and Ansible owns what runs on it.

## Cleanup

The lab ends with `terraform plan -destroy` and `terraform destroy` from the same folder, which removes everything tracked in this project's state. No post-destroy screenshot was kept.

## Conclusion

Terraform and Ansible together created, configured, and removed a working web server with a handful of commands.
