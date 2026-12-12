# Lab 5 — CI/CD with Terraform, Ansible, Docker, and AWS

[Lab guide](LAB.md)

**Date:** 24 November 2026 · **Environment:** macOS, Docker Desktop, Terraform, Ansible (Compose control container), AWS CLI, GitHub Actions

## Objective

Combine several DevOps practices in one repeatable workflow: infrastructure with Terraform, configuration with Ansible, local containers with Docker Compose, a temporary AWS resource managed with Terraform and the AWS CLI, and automatic checks with GitHub Actions.

## Project layout

| Component | Path | Role |
|---|---|---|
| Terraform — Docker | `lab4/terraform/terraform/main.tf` | Nginx image and the local `tf-web` container |
| Ansible — Docker | `lab4/ansible/ansible/playbook.yml` | Installs software, publishes HTML pages, starts Nginx on `web1` and `web2` |
| Compose | `lab4/ansible/docker-compose.yml` | `control`, `web1`, `web2` |
| Terraform — AWS | `lab5/terraform-aws/main.tf` | S3 bucket with versioning |
| CI | `.github/workflows/check.yml` | Terraform format and validation, Ansible syntax check |

## Implementation and results

### S3 with Terraform

The plan proposed `aws_s3_bucket.lab` (`wael-lab5-1123-automation-lab`) and `aws_s3_bucket_versioning.lab` in `us-east-1`.

```text
Plan: 2 to add, 0 to change, 0 to destroy.
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
$ aws s3api get-bucket-versioning --bucket wael-lab5-1123-automation-lab
{ "Status": "Enabled" }
Destroy complete! Resources: 2 destroyed.
```

### Ansible and idempotency

I extended the playbook to install Nginx, publish a host-specific page, and start Nginx.

```text
<h1>Hello from web1</h1>
<h1>Hello from web2</h1>

PLAY RECAP
web1 : ok=7 changed=0 unreachable=0 failed=0
web2 : ok=7 changed=0 unreachable=0 failed=0
```

### Terraform-managed Docker container

```text
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
0.0.0.0:8088->80/tcp   tf-web
```

Changing the published host port (for example 8080 → 8081) changes only the container's port mapping; the container still listens on 80 inside. My screenshot shows port 8088, not a captured 8080 → 8081 plan.

### GitHub Actions

| Job | Checks | Result |
|---|---|---|
| `terraform` | `fmt -check`, `init -backend=false`, `validate` for the Docker configuration | Passed |
| `terraform-aws` | The same for the S3 configuration | Passed |
| `ansible` | `ansible-playbook --syntax-check` | Passed |

Run #2, “Fix GitHub Actions working directories”, on commit `254bbdc` passed all three jobs. CI never applies infrastructure or starts containers.

## Errors and troubleshooting

| Problem | Resolution |
|---|---|
| The AWS provider found no credentials while the AWS CLI worked. | Made the same temporary AWS credentials available to Terraform in that shell. |
| The Docker provider could not reach `/var/run/docker.sock`. | Aligned the Docker context used by the CLI and by the provider. |
| The first CI run failed in all three jobs. | The job logs showed template paths (`lab1-terraform/…`, `lab2-ansible/…`, `lab3-ci-cd/…`). After changing them to the real `lab4` and `lab5` folders, run #2 passed. |
| Unsure what Git would commit from the repository root. | Checked the staged file list before committing; no state files or credentials were included. |

## Security considerations

- `.gitignore` excludes `.terraform/`, `*.tfstate`, `*.tfstate.*`, variable files, `.env`, and keys. The provider lock files stay tracked.
- CI has no cloud credentials because it only validates code.
- The S3 bucket was destroyed right after verification.

## Results summary

| Requirement | Result |
|---|---|
| Terraform AWS init and validate | Successful |
| AWS plan and apply | 2 added |
| S3 versioning | Enabled |
| AWS cleanup | 2 destroyed |
| Nginx pages | `Hello from web1`, `Hello from web2` |
| Ansible second run | `changed=0`, `failed=0` on both hosts |
| Docker Terraform apply | `tf-web` on host port 8088 |
| GitHub Actions | 3 of 3 jobs passed |

Evidence: `01-folder-structure.png` to `12-github-actions.png`.

## Lessons learned

- Read the failing job log first: here every failure was a path, not the code.
- Plan → apply → verify → destroy keeps cloud exercises cheap and safe.
- An idempotent playbook proves itself with `changed=0` on the second run.

## Cleanup

The S3 bucket was destroyed. The local containers were removed later; the final leftover check in automation Lab 12 also confirmed that the bucket no longer existed.

## Conclusion

The repository now checks its own Terraform and Ansible code on every push, and the S3 exercise went through a full, verified lifecycle. This work was carried forward as automation Lab 3.
