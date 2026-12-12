# DevOps Training Portfolio

Hands-on work from the **BZU × Progineer DevOps / CloudOps training** (October – December 2026), part of my DevOps & Cloud Management internship.

The program followed the software delivery lifecycle: Linux and Git, containers, CI/CD, cloud infrastructure as code, deployment and automation, and finally cleanup. Each lab has two files:

- **LAB.md** — the lab guide as it was given.
- **REPORT.md** — my report: objective, what I built, results, problems and how I fixed them, security notes, and lessons learned.

## Skills covered

| Area | What I did |
|---|---|
| Linux and Git | Branching, merging, resolving conflicts, ignoring secrets, file permissions, shell scripting |
| Docker | Dockerfiles and layer caching, Compose stacks with PostgreSQL and MariaDB, volumes, health checks, scaling behind Traefik, Docker Swarm |
| CI/CD | GitHub Actions that validate Terraform and Ansible, test the app, publish tagged images to GHCR, and deploy on demand |
| AWS | IAM, S3, VPC, EC2, ALB, Elastic IP, SQS, RDS, instance roles with permissions boundaries |
| Infrastructure as code | Terraform plans, state, drift detection and repair, sensitive variables |
| Configuration and deployment | Ansible inventories, templates, handlers, `--check --diff`, idempotent runs, health-checked deploys and rollback |
| Operations | Health endpoints, logs, failure testing, least-privilege access, verified cleanup |

## Foundations

| # | Lab | Guide | Report |
|---|---|---|---|
| 0 | Drillbook — Git, Docker, and AWS | [LAB](foundations/00-drillbook/LAB.md) | [REPORT](foundations/00-drillbook/REPORT.md) |
| 1 | AWS foundations — S3, VPC, EC2, ALB | [LAB](foundations/01-aws-ec2-s3-vpc-alb/LAB.md) | [REPORT](foundations/01-aws-ec2-s3-vpc-alb/REPORT.md) |
| 2 | Docker load balancing — Traefik and MariaDB | [LAB](foundations/02-docker-load-balancing/LAB.md) | [REPORT](foundations/02-docker-load-balancing/REPORT.md) |
| 3 | One EC2 server with Terraform and Ansible | [LAB](foundations/03-ec2-terraform-ansible/LAB.md) | [REPORT](foundations/03-ec2-terraform-ansible/REPORT.md) |
| 4 | Terraform and Ansible on local Docker | [LAB](foundations/04-terraform-ansible-docker/LAB.md) | [REPORT](foundations/04-terraform-ansible-docker/REPORT.md) |
| 5 | CI/CD with Terraform, Ansible, Docker, and AWS | [LAB](foundations/05-ci-cd-terraform-ansible-aws/LAB.md) | [REPORT](foundations/05-ci-cd-terraform-ansible-aws/REPORT.md) |

## Automation training — “Put the Team Status Board online”

One running project: a small Flask app where a team posts short status messages. Over twelve labs I packaged it, built it in CI, created its AWS infrastructure with Terraform, configured the server and deployed it with Ansible, added a one-click deploy, and removed everything at the end.

```mermaid
flowchart LR
  U[User] -->|POST /messages| W[web container]
  W -->|send| Q[(SQS queue)]
  K[worker container] -->|receive + delete| Q
  K -->|INSERT| D[(RDS PostgreSQL)]
  W -->|GET / lists messages| D
  R{{IAM role on EC2}} -.permits.-> W
  R -.permits.-> K
```

| # | Lab | Tools | Guide | Report |
|---|---|---|---|---|
| 1 | Terraform | Terraform, Docker | [LAB](automation/01-terraform/LAB.md) | [REPORT](automation/01-terraform/REPORT.md) |
| 2 | Ansible | Ansible, Compose | [LAB](automation/02-ansible/LAB.md) | [REPORT](automation/02-ansible/REPORT.md) |
| 3 | CI and the take-home | GitHub Actions, Terraform, AWS S3 | [LAB](automation/03-ci-cd/LAB.md) | [REPORT](automation/03-ci-cd/REPORT.md) |
| 4 | Docker and Compose | Docker, PostgreSQL | [LAB](automation/04-docker/LAB.md) | [REPORT](automation/04-docker/REPORT.md) |
| 5 | Build and publish the image in CI | GitHub Actions, GHCR | [LAB](automation/05-ci-image/LAB.md) | [REPORT](automation/05-ci-image/REPORT.md) |
| 6 | EC2 server | Terraform, EC2, Elastic IP | [LAB](automation/06-ec2-infrastructure/LAB.md) | [REPORT](automation/06-ec2-infrastructure/REPORT.md) |
| 7 | SQS queue and IAM role | Terraform, SQS, IAM | [LAB](automation/07-queue-iam/LAB.md) | [REPORT](automation/07-queue-iam/REPORT.md) |
| 8 | Private PostgreSQL | Terraform, RDS | [LAB](automation/08-database/LAB.md) | [REPORT](automation/08-database/REPORT.md) |
| 9 | Prepare the server | Ansible | [LAB](automation/09-ansible-server/LAB.md) | [REPORT](automation/09-ansible-server/REPORT.md) |
| 10 | Deploy and roll back | Ansible, Docker | [LAB](automation/10-ansible-deploy/LAB.md) | [REPORT](automation/10-ansible-deploy/REPORT.md) |
| 11 | Deploy button | GitHub Actions, Ansible | [LAB](automation/11-deploy-button/LAB.md) | [REPORT](automation/11-deploy-button/REPORT.md) |
| 12 | Clean up everything | Terraform, AWS CLI | [LAB](automation/12-cleanup/LAB.md) | [REPORT](automation/12-cleanup/REPORT.md) |

## Notes

- AWS account IDs, IP addresses, and resource IDs are removed from this repository. No credentials, state files, or keys are included.
- Screenshot file names in the reports refer to the evidence submitted with the training; the images are not stored here.
- All AWS resources created during the training were destroyed and verified in Lab 12.

**Author:** Wael Mahfouz — Computer Engineering, Birzeit University
