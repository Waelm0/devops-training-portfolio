# AWS Lab 1 — One EC2 + Terraform + Ansible

**Purpose:** Build and tear down a small AWS web app by typing the Terraform and Ansible commands yourself. **No deploy.sh, no destroy.sh, no ALB, no S3, no CI/CD.**

| Runs on your Mac | Created on AWS |
|---|---|
| Terraform and Ansible CLIs | One VPC, subnet, internet gateway and route |
| SSH private key (`~/.ssh/aws-lab1-key`) | One EC2 key-pair public key |
| `main.tf`, `inventory.ini`, `ansible.cfg`, `playbook.yml` | One EC2 t3.micro server + security group |
| A copy of the HTML page | Nginx serving the HTML page |

**AWS profile:** `lab-management`; **region:** `eu-central-1`; **AWS account:** check it is `<AWS_ACCOUNT_ID>` before applying. AWS charges may apply for EC2/EBS/public IPv4, even during a training lab. **This project is separate from your earlier 27-resource project; it will not remove those resources if they are still running.**

## 1. Local setup (Mac)

Open Terminal from this project folder:

```bash
export AWS_PROFILE=lab-management
export AWS_REGION=eu-central-1
aws sts get-caller-identity
terraform version
ansible --version
```

Only if you do NOT have `~/.ssh/aws-lab1-key` yet:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/aws-lab1-key -N "" -C "aws-lab1"
chmod 600 ~/.ssh/aws-lab1-key
```

Keep the **private** SSH key on your Mac. Terraform uploads the **public** `.pub` key only. Do not commit private keys or Terraform state to Git.

## 2. Terraform lab — create AWS resources

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
curl -4 https://checkip.amazonaws.com
nano terraform.tfvars   # Replace YOUR_PUBLIC_IP with the address from curl, keeping /32
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply        # Read the plan; approve with 'yes'
terraform output
```

`terraform init` downloads the AWS provider; `plan` previews changes; `apply` provisions the resources. Terraform uses **local state** (`terraform.tfstate`) in THIS terraform folder; keep it for the later `destroy`.

## 3. Ansible lab — install and publish app on the EC2 server

While still in the `terraform` directory, use Terraform's output to populate the inventory. You are editing an ordinary INI file; this one command saves you from retyping the IP:

```bash
printf '[web]\nweb1 ansible_host=%s ansible_user=ec2-user\n' \
  "$(terraform output -raw public_ip)" > ../ansible/inventory.ini
```

Connect once with SSH and confirm the server host key **after verifying its identity** (EC2 console or instance details). It may not be reachable immediately after apply:

```bash
ssh -i ~/.ssh/aws-lab1-key ec2-user@"$(terraform output -raw public_ip)"
# When SSH succeeds, type: exit
```

Then configure it:

```bash
cd ../ansible
ansible-inventory --list
ansible web -m ansible.builtin.ping --private-key ~/.ssh/aws-lab1-key
ansible-playbook playbook.yml --syntax-check
ansible-playbook playbook.yml --private-key ~/.ssh/aws-lab1-key
```

A successful play recap usually shows `failed=0` and `unreachable=0`. Re-run the playbook: an idempotent configuration should generally report `changed=0` if nothing changed.

## 4. Test the AWS web app

From the `ansible` folder:

```bash
curl "$(terraform -chdir=../terraform output -raw website_url)"
```

Or open the URL from:

```bash
terraform -chdir=../terraform output -raw website_url
```

The simple web page has a click counter in the browser. It is a front-end demo, not a backend/database app.

## 5. Terraform lab — inspect state and destroy EVERYTHING this lab created

```bash
cd ../terraform
terraform state list
terraform plan -destroy
terraform destroy    # Approve with 'yes' ONLY when ready
```

This destroys only resources tracked by this project's `terraform.tfstate`. It will **not** clean up infrastructure managed by the *old* AWS Lab 1 Terraform directory. Keep the state file and the private key until cleanup succeeds. Never run `destroy` from an empty or different Terraform directory.

## Troubleshooting

- **Terraform says 'empty directory':** run it from the `terraform/` directory (or use `terraform -chdir=terraform ...` from project root).
- **Terraform file() says SSH** `.pub` **missing:** create `~/.ssh/aws-lab1-key` first.
- **Ansible 'no hosts matched':** inspect `ansible/inventory.ini` and replace the placeholder using `terraform output -raw public_ip`.
- **SSH times out:** check your public IP hasn't changed; update `ssh_cidr` in `terraform.tfvars`, then rerun `terraform apply` to update the security group.
- **SSH permission denied:** use the matching `~/.ssh/aws-lab1-key`, user `ec2-user`, and `chmod 600` on the private key.
- **AWS already has the resource name:** confirm you don't have a previous mini lab in the same account/region; if so, don't import or delete anything blindly.
- **HTTP page doesn't load:** verify Ansible's recap, `curl` the EC2 IP, and check SSH connection before investigating AWS security groups.
