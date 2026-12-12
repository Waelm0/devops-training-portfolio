# Lab 6 — EC2 server with Terraform

[Lab guide](LAB.md)

**Date:** 1 December 2026 · **Environment:** macOS, Terraform 1.17, AWS provider 5.x, AWS `eu-central-1`

## Objective

Provision an Ubuntu 24.04 EC2 server with an SSH key, a security group, and an Elastic IP. Learn to read Terraform plans for create, in-place update, replace, and drift, and repair a deliberate manual change.

## Architecture

My Mac (Terraform, SSH) → AWS `eu-central-1`: an EC2 `t3.micro` instance running Ubuntu 24.04, an AWS key pair built from my local public key, a security group, and an Elastic IP. This Terraform folder (`lab6-server/terraform`) keeps growing through Labs 7 and 8.

## Implementation

- Set the lab prefix, instance type `t3.micro`, and SSH access limited to my own public address (`/32`) in a local, Git-ignored `terraform.tfvars`.
- `server.tf` creates the key pair, the instance, the security group, and the Elastic IP. The security group allows TCP 22 from my address only, TCP 80 from anywhere, and all outbound traffic.
- The instance requires IMDSv2 tokens and allows a two-hop metadata response, which the containers in later labs need.
- `outputs.tf` exposes the instance ID, public IP, security group ID, and a ready-to-use SSH command.

```bash
terraform init
terraform plan
terraform apply
ssh ubuntu@<elastic-ip>
terraform plan            # after each experiment
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Identity and tools | The `devops` IAM user could access the account; Terraform and an Ed25519 SSH key were ready. | `01-user-aws-identity-default-vpc.png`, `02-user-terraform-version-ssh-key.md` |
| First apply | Terraform created the key pair and the EC2 instance in Frankfurt. | `05-user-initial-terraform-plan.png`, `06-user-initial-apply.png`, `07-user-running-instance.png` |
| Security group | Created and attached to the running instance. | `09-user-security-group-plan.md`, `10-user-security-group-apply-and-attachment.png` |
| Elastic IP and SSH | The Elastic IP was associated, I logged in as `ubuntu`, and the server reported Ubuntu 24.04.5 LTS. `curl` on port 80 failed quickly because no web server was installed yet. | `11-user-elastic-ip-plan.md`, `12-user-elastic-ip-apply-outputs.png`, `13-user-ssh-ubuntu-and-port80.png` |
| Reading plans | Changing `t3.micro` to `t3.small` gave an in-place `~` update. Setting a fake AMI gave an EC2 `-/+` replacement plus a `~` Elastic IP reassociation. I applied neither; after reverting both, the plan showed no changes. | `14-user-instance-type-plan.md`, `16-user-ami-replacement-plan.txt`, `17-user-final-clean-plan-after-tests.md` |
| Drift and repair | I deleted the TCP 80 rule with the AWS CLI. Terraform detected it as one in-place change, `terraform apply` restored it, and the final plan was clean. | `18-user-http-rule-drift-plan.md`, `19-user-drift-repair-and-clean-plan.png` |

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| `terraform plan` failed with `No valid credential sources found`, although `aws sts get-caller-identity` worked. | The AWS CLI was signed in with `aws login`, and that credential cache is not read by this AWS provider version. I added a separate AWS profile that uses `credential_process` with `aws configure export-credentials`, and pointed Terraform at it. No credentials went into Terraform files. |
| One screenshot showed the default security group in `us-east-1`. | Wrong region selected in the console. I switched to `eu-central-1` and did not use that screenshot as evidence. |
| `curl` to port 80 was refused. | Expected at this stage: nothing was listening on the server yet. |

## Security considerations

- SSH is open only to my `/32` address; port 80 is the only public port.
- `terraform.tfvars`, state files, and the private SSH key are Git-ignored.
- IMDSv2 is required, which protects the instance metadata from simple request forgery.

## Lessons learned

- `+` creates, `~` updates in place, and `-/+` replaces. Always read which one the plan shows before applying.
- Terraform makes manual changes visible as drift and can put things back.
- An Elastic IP survives an instance replacement but is released by `terraform destroy`.

## Cleanup

The server and Elastic IP were kept running for Labs 7–11 and destroyed with the rest of the stack in Lab 12.

## Conclusion

The server, network rules, and fixed address are now managed as code, and I can predict from a plan whether a change will update or replace the server.
