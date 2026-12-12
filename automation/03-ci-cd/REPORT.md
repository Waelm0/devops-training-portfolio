# Lab 3 — CI and the take-home

[Lab guide](LAB.md)

**Date:** 24 November 2026 · **Environment:** macOS, GitHub Actions, Terraform, Ansible in Docker Compose, AWS CLI

## Objective

Validate the Terraform and Ansible code on every push with GitHub Actions, extend the Lab 2 playbook to serve a page from both containers, and run a complete plan → apply → verify → destroy cycle for a private S3 bucket on AWS.

## Implementation

- **CI workflow.** Placed `.github/workflows/check.yml` and `.gitignore` at the repository root. The workflow has three jobs that run on every push and pull request:

  | Job | What it checks |
  |---|---|
  | `terraform` | `terraform fmt -check`, `terraform init -backend=false`, and `terraform validate` for the Docker configuration |
  | `terraform-aws` | The same checks for the S3 configuration |
  | `ansible` | Installs Ansible and runs `ansible-playbook --syntax-check` |

  None of the jobs talk to Docker or AWS; they only check that the code is valid.

- **Nginx on both hosts.** Added tasks that install Nginx, publish a page containing the host name, and start Nginx on `web1` and `web2`.
- **S3 bucket.** `terraform-aws/main.tf` creates a bucket and enables versioning on it.

```bash
terraform init && terraform validate
terraform plan
terraform apply
aws s3api get-bucket-versioning --bucket <bucket-name>
terraform destroy
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Folder layout | Workflow and `.gitignore` at the repository root; lab folders below. | `01-folder-structure.png` |
| Terraform init and validate | Provider installed; `Success! The configuration is valid.` | `02-terraform-init-validate.png` |
| AWS identity and plan | `aws sts get-caller-identity` confirmed the account. The plan proposed `aws_s3_bucket.lab` and `aws_s3_bucket_versioning.lab`: `Plan: 2 to add, 0 to change, 0 to destroy.` | `03-awsid-terraform-plan.png` |
| Apply | `Apply complete! Resources: 2 added, 0 changed, 0 destroyed.` in `us-east-1`. | `04-terraform-apply.png` |
| Bucket verification | The bucket existed and `get-bucket-versioning` returned `"Status": "Enabled"`. | `05-confirmation-for-apply.png` |
| Destroy | `Destroy complete! Resources: 2 destroyed.` | `06-terraform-destroy.png` |
| Earlier Ansible run | The curl and message-of-the-day tasks from Lab 2 ran on both hosts. | `07-ansible-run.png` |
| Nginx pages | `curl` returned `<h1>Hello from web1</h1>` and `<h1>Hello from web2</h1>`. | `08-nginx-both-hosts.png` |
| Idempotent repeat | Second run with the Nginx tasks: `ok=7 changed=0 unreachable=0 failed=0` on both hosts. | `09-ansible-confirmation.png` |
| Terraform Docker container | `tf-web` running on host port `8088`. | `10-terraform-docker-port.png` |
| Safe staging | `git status` before the commit listed source files only, with no state files or credentials. | `11-git-safe-staging.png` |
| GitHub Actions | Run #2 on commit `254bbdc` passed all three jobs. | `12-github-actions.png` |

**Port-change question from Lab 1.** Moving Nginx from host port 8080 to 8081 changes only the published port, so the plan proposes a change to `docker_container.web` alone; the container still listens on port 80 inside. My screenshot shows the applied port `8088`, not a captured 8080 → 8081 plan.

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| All three CI jobs failed on the first push. | The job logs showed wrong `working-directory` paths copied from the template. After correcting the paths to the real folders, run #2 passed. |
| The Terraform AWS provider could not find credentials while the AWS CLI worked. | The CLI used a browser-based login session. I made the same temporary credentials available to Terraform in that shell. |
| The Terraform Docker provider could not reach `/var/run/docker.sock`. | Aligned the Docker context used by the CLI and by the provider. |

## Security considerations

- `.gitignore` excludes `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfvars`, `.env`, and key files. The provider lock file stays tracked.
- I checked the staged file list before committing to make sure no state or credentials were included.
- The CI workflow needs no AWS keys because it never applies anything.
- The bucket was private and was destroyed after verification.

## Lessons learned

- CI catches broken code before anyone applies it; reading the job log points straight to the failing step.
- Every cloud exercise ends with `destroy` and a check that the resource is gone.
- Idempotency still holds after adding new tasks: the second run reports `changed=0`.

## Cleanup

The S3 bucket and its versioning configuration were destroyed. The Lab 12 leftover check later confirmed that the bucket no longer existed.

## Conclusion

The repository now validates itself on every push, Ansible serves a page from both hosts, and a real AWS resource went through a complete, verified lifecycle.
