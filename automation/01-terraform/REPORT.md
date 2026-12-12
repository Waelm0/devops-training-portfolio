# Lab 1 — Terraform

[Lab guide](LAB.md)

**Date:** 19 November 2026 · **Environment:** macOS, Docker Desktop, Terraform with the `kreuzwerker/docker` provider

## Objective

Use Terraform to create a local Nginx container, read the plan before applying it, change the published port, confirm that a repeated apply changes nothing, and destroy what the state created.

## Implementation

- Worked in `lab1-terraform/terraform`. `main.tf` declares the Docker provider, a `docker_image.nginx` resource for `nginx:stable-alpine` with `keep_locally = true`, and a `docker_container.web` resource named `tf-web` that publishes container port 80.
- Ran `terraform init` to download the pinned Docker provider, then `terraform plan` to preview the two resources.
- Ran `terraform apply`, approved the plan, and checked the container in Docker Desktop.

```bash
terraform init
terraform plan
terraform apply
docker ps --filter name=tf-web
terraform destroy
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Plan | Two resources marked `+`: `docker_image.nginx` and `docker_container.web`. `Plan: 2 to add, 0 to change, 0 to destroy.` | `terraformindocker.png` |
| Apply | `Apply complete! Resources: 2 added, 0 changed, 0 destroyed.` | `terraformindocker.png` |
| Running container | Docker Desktop showed `tf-web` running and publishing `8088:80`. | `terraformindocker.png` |

My configuration published host port `8088` rather than the guide's `8080`. The port-change step works the same way on any port: changing only the `external` value makes the next plan propose a change to `docker_container.web` only, while the image stays unchanged; whether the provider updates or replaces the container has to be read from that plan. I did not capture that plan, so it is not claimed as a tested result.

## Errors and troubleshooting

| Problem | Resolution |
|---|---|
| Terraform's Docker provider could not reach `/var/run/docker.sock` although Docker Desktop was running. | Pointed the Docker CLI context and the Terraform provider at the same Docker engine socket, then re-ran `terraform init` and `apply`. |

## Security considerations

Everything ran against the local Docker daemon, so no cloud credentials were involved. `terraform.tfstate` stays in the lab folder and is excluded from Git in Lab 3.

## Lessons learned

- Terraform compares the configuration with its state file and applies only the difference.
- `+` means create, `~` means update in place. Reading the plan before typing `yes` is the habit that matters.
- `destroy` removes only what this directory's state recorded; `keep_locally` keeps the image for the next apply.

## Cleanup

I ran `terraform destroy` at the end of the lab. The stopped `tf-web` container that remained was removed during the final cleanup in Lab 12.

## Conclusion

Terraform created and managed a local container from a configuration file, which set up the plan → apply → destroy cycle used in every later lab.
