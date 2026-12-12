# Lab 4 — Terraform and Ansible on local Docker

[Lab guide](LAB.md)

**Date:** 19 November 2026 · **Environment:** macOS, Docker Desktop, Terraform, Docker Compose

## Objective

Practise Terraform and Ansible without any cloud cost: Terraform manages an Nginx container through the Docker provider, and Ansible configures two SSH-enabled containers started with Compose.

## Part 1 — Terraform on Docker

`main.tf` declares the Docker provider, the `nginx:stable-alpine` image, and a container named `tf-web`.

```bash
terraform init
terraform plan
terraform apply
docker ps --filter name=tf-web
terraform destroy
```

| Check | Result |
|---|---|
| Plan | `docker_image.nginx` and `docker_container.web` marked `+`; `Plan: 2 to add, 0 to change, 0 to destroy.` |
| Apply | `Apply complete! Resources: 2 added, 0 changed, 0 destroyed.` |
| Container | Docker Desktop showed `tf-web` running and publishing `8088:80`. |

Evidence: `terraformindocker.png`.

## Part 2 — Ansible on Docker

Compose starts `control` (Ansible) and two SSH targets, `web1` and `web2`. The playbook installs `curl` and writes a message of the day with each host's name.

```bash
docker compose build
docker compose up -d
docker compose ps -a
docker compose exec control ansible-playbook playbook.yml
```

| Check | Result |
|---|---|
| Stack | `control`, `web1`, and `web2` up. |
| Connectivity | `Connected to web1` and `Connected to web2`. |
| Play recap | `ok=4 changed=2 unreachable=0 failed=0` on both hosts. |

Evidence: `ansibleindocker.png`.

## Errors and troubleshooting

| Problem | Resolution |
|---|---|
| Terraform's Docker provider could not reach `/var/run/docker.sock` while Docker Desktop was running. | Pointed the provider at the same Docker engine socket the CLI uses. |

## Security considerations

Everything ran locally; no cloud credentials were used. Terraform state stays in the lab folder and is excluded from Git.

## Lessons learned

- The plan → apply → destroy cycle works the same with a local provider, which makes it a safe place to learn.
- Ansible needs only SSH and Python on the target; the targets here are just containers.

## Cleanup

The same containers were reused in Lab 5. The final leftover check in automation Lab 12 confirmed that no containers from these exercises remained.

## Conclusion

Both tools worked end to end on my own machine. These two exercises became Labs 1 and 2 of the automation series and are reused in the CI lab.
