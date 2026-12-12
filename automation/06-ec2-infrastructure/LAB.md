# Lab 6 — Create a server on AWS with Terraform

About 75 minutes. You will create an Ubuntu server on AWS, open the right ports on it, give it a fixed IP address, and learn to read a plan before you apply it.

Lab 1 used Terraform with Docker on your laptop. This lab uses the same loop (`init`, `plan`, `apply`, `destroy`) against a real cloud. New ideas: variables, data sources, outputs, a security group, and a fixed (Elastic) IP.

Labs 7 and 8 add to **this same folder**. Keep working here and do not copy it.

## Cost

Everything in this series runs in **eu-central-1** (Frankfurt). The server, the fixed IP, and later the database cost money for every hour they exist. AWS also charges a small hourly fee for every public IPv4 address, including an Elastic IP that is attached to a server. Whether any of it is covered by a free tier depends on your account, so do not assume it is.

The rule for the whole series: when you stop for the day, run `terraform destroy` in this folder. The next day, `terraform apply` builds it again. Lab 12 checks that nothing is left.

## What is in this folder

| Path | Role |
|---|---|
| `terraform/main.tf` | The AWS provider, default tags, and two lookups (the default network and the Ubuntu image) |
| `terraform/variables.tf` | The settings you can change: region, your name prefix, your IP, the key, the server size |
| `terraform/server.tf` | An SSH key pair and the server. **You add the firewall and the fixed IP here** |
| `terraform/outputs.tf` | Values Terraform prints after an apply. **You add more** |
| `terraform/terraform.tfvars.example` | A template for your own values |

Terraform reads every `.tf` file in the folder as one configuration. Splitting it into several files is only for people reading it.

## Before you start

- Run these commands in WSL, from the repository root.
- `aws sts get-caller-identity` prints your account and user. If it fails, fix your AWS CLI profile first.

```bash
cd lab6-server/terraform
```

## 1. Make an SSH key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/status-board -N ""
ls -l ~/.ssh/status-board*
```

This creates two files. `status-board` is the **private** key. It never leaves your machine. `status-board.pub` is the **public** key. Terraform uploads it to AWS so the server lets you in. `-N ""` means no passphrase, because Ansible and GitHub Actions must be able to use the key without typing anything.

Keep the key in your WSL home directory, as shown. On a Windows folder under `/mnt/c`, SSH refuses a key whose permissions are too open.

## 2. Read the starter files

Open the files in `terraform/` and find these:

| Where | What it does |
|---|---|
| `provider "aws"` with `default_tags` | Every resource created gets the tags `Project`, `Owner` and `ManagedBy`. In Lab 12 you search for leftovers by these tags |
| `data "aws_vpc" "default"` | A **data source** reads something that already exists. This one finds your account's default network |
| `data "aws_ami" "ubuntu"` | Finds the newest Ubuntu 24.04 image published by Canonical. Image ids differ per region, so you look it up instead of pasting an id |
| `variable` blocks | Settings with a description and, sometimes, a default. `name_prefix` and `my_ip_cidr` have no default, so you must set them |
| `file(pathexpand(...))` in `server.tf` | Reads your public key from disk. `pathexpand` turns `~` into your home directory, which `file` does not do on its own |
| `metadata_options` | Settings for the server's metadata service. Lab 7 explains why the hop limit is `2` |

## 3. Tell Terraform who you are

Find your public IP:

```bash
curl -s https://checkip.amazonaws.com
```

Create your values file and edit it. Use a lowercase prefix with a few digits, unique to you, and your IP followed by `/32`:

```bash
cp terraform.tfvars.example terraform.tfvars
```

```hcl
name_prefix = "ada-4821"
my_ip_cidr  = "203.0.113.7/32"
```

Terraform loads `terraform.tfvars` by itself. The folder's `.gitignore` keeps this file out of git.

## 4. Create the first version

```bash
terraform init
terraform plan
terraform apply
```

The plan should end with `Plan: 2 to add, 0 to change, 0 to destroy.` The two resources are the key pair and the server. Type `yes`.

Check that it exists and carries your tags:

```bash
aws ec2 describe-instances --region eu-central-1 \
  --filters "Name=tag:Project,Values=status-board" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,InstanceType,PublicIpAddress]" --output table
```

This server has an address, but nobody can reach it: it uses the network's default firewall, which allows nothing in from outside.

## 5. Add the firewall

A **security group** is a firewall for a server. Add this to the end of `server.tf`:

```hcl
resource "aws_security_group" "web" {
  name        = "${var.name_prefix}-board-web"
  description = "SSH from my IP, web from anywhere"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "SSH from my IP only"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.my_ip_cidr]
  }

  ingress {
    description = "Web traffic from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "Allow all outgoing traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

`ingress` is traffic coming in, `egress` is traffic going out. `/32` means exactly one address. `0.0.0.0/0` means every address. The server needs outgoing traffic to download packages and Docker images.

Attach it to the server by adding one line inside `resource "aws_instance" "web"`, below `key_name`:

```text
  vpc_security_group_ids = [aws_security_group.web.id]
```

Run `terraform fmt`. It lines up the `=` signs in `server.tf` (and prints the file name it changed). Do this after every edit, as in Lab 3, where CI rejected files that were not formatted. Then run `terraform plan`. You should see two different symbols:

- `+` for `aws_security_group.web`, a new resource.
- `~` for `aws_instance.web`, an **in-place update**. The server keeps running; only its security group changes.

Apply it.

## 6. Add a fixed IP

A server's automatic public IP changes if the server is stopped and started or replaced. An **Elastic IP** is an address you keep. Add this to the end of `server.tf`:

```hcl
resource "aws_eip" "web" {
  domain   = "vpc"
  instance = aws_instance.web.id
}
```

Add these to `outputs.tf`:

```hcl
output "public_ip" {
  value = aws_eip.web.public_ip
}

output "ssh_command" {
  value = "ssh -i ~/.ssh/status-board ubuntu@${aws_eip.web.public_ip}"
}

output "security_group_id" {
  value = aws_security_group.web.id
}
```

Plan and apply. The plan shows one `+` (the Elastic IP). After the apply Terraform prints the outputs. You can print them again at any time:

```bash
terraform output
terraform output -raw public_ip
```

Write down the public IP. Lab 9 puts it in the Ansible inventory.

## 7. Connect to the server

```bash
$(terraform output -raw ssh_command)
```

Answer `yes` to the fingerprint question the first time. You are logged in as `ubuntu`. Look around, then leave:

```bash
cat /etc/os-release
exit
```

Now test the web port from your laptop:

```bash
curl -m 5 http://$(terraform output -raw public_ip)
```

You should get `Connection refused`. That is progress: the firewall let you through, but no program is listening on port 80 yet. Before step 5 the same command would have waited and said `timed out`. A **timeout** usually means a firewall is dropping the traffic. **Refused** means the traffic arrived and nothing answered. Lab 10 puts the app there.

## 8. Read three plans without applying them

Make each edit, run `terraform plan`, read it, and **undo the edit**. Do not apply any of them.

1. In `variables.tf` change the `instance_type` default to `t3.small`. The server shows `~` and `instance_type`. That is an update in place; the server restarts briefly.
2. In `server.tf` set `ami = "ami-0123456789abcdef0"` on the server. It shows `-/+` and `# forces replacement`. The server would be destroyed and created again. The Elastic IP shows `~` because it would move to the new server. This is why you attached a fixed IP: the address survives a replaced server.
3. Remove both edits and run `terraform plan`. It says `No changes.`

Remember the rule: `+` create, `~` change in place, `-` destroy, `-/+` replace. Always look for `forces replacement` before you type `yes`.

## 9. Let someone change it by hand

Someone "helpfully" closes port 80 in the console. Do the same from the command line:

```bash
aws ec2 revoke-security-group-ingress --region eu-central-1 \
  --group-id $(terraform output -raw security_group_id) \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
terraform plan
```

Terraform compares the file with what really exists and shows `~` on the security group: it wants to add the rule back. This is **drift**, a difference between the code and reality. Apply to fix it:

```bash
terraform apply
terraform plan
```

The last plan says `No changes.`

## 10. Stop or continue

If you continue to Lab 7 now, leave everything running.

If you stop for the day:

```bash
terraform destroy
```

Next time, `terraform apply` builds everything again in a few minutes. Note one thing: the Elastic IP is released by `destroy`, so the next apply gives you a **different** address. An Elastic IP survives a replaced server, not a destroyed one. Update the IP wherever you copied it (Lab 9 and later).

## Done when

- `terraform output` shows `public_ip`, `ssh_command` and `security_group_id`.
- You can log in to the server with `ssh`.
- `curl -m 5` to port 80 says `Connection refused`, and you can explain why that differs from a timeout.
- You can point at a `+`, a `~` and a `-/+` in a plan and say what each means for the server.
- A plan right after the drift fix says `No changes.`

## If you finish early

Run `terraform state list` and `terraform show`. Match each line in the state with a block in your `.tf` files. Then run `terraform fmt` and see which files it changes, if any.

## If something fails

| What you see | What to do |
|---|---|
| `Your query returned no results` for `aws_ami` | The image name has no match in your region. Run `aws ec2 describe-images --region eu-central-1 --owners 099720109477 --filters "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" --query "length(Images)"`. If the answer is `0`, tell your instructor |
| `Invalid function argument` or `no file exists` for the public key | Step 1 was skipped, or `public_key_path` is wrong. Run `ls ~/.ssh/status-board.pub` |
| `InvalidKeyPair.Duplicate` | A key pair with that name exists. Change `name_prefix`, or remove the leftover with `aws ec2 delete-key-pair --region eu-central-1 --key-name PREFIX-board` if it is yours |
| `UnauthorizedOperation` or `not authorized to perform` | Your AWS user lacks a permission. Send the full message to your instructor |
| `No valid credential sources found` | Run `aws sts get-caller-identity`. If you use a named profile, run `export AWS_PROFILE=your-profile` |
| `ssh` says `Permission denied (publickey)` | Use the user `ubuntu` and the key `~/.ssh/status-board`. Copy the command from `terraform output ssh_command` |
| `ssh` waits and times out | Your IP changed (a new network, or a VPN). Update `my_ip_cidr` in `terraform.tfvars` and apply. The plan shows a `~` on the security group |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` | The server was rebuilt and its fingerprint is new. Run `ssh-keygen -R THE-IP`, then connect again |
| `VPCIdNotSpecified` or no default network | The account has no default VPC. Tell your instructor |
