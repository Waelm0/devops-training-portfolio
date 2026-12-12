# Lab 1 — Terraform

About 25 minutes. You will create an Nginx container from a Terraform file, change it, and destroy it.

Terraform reads a file that describes what should exist, compares that file with what it already created, and applies only the difference. The Docker provider talks to the Docker daemon on your machine, so a failed apply costs nothing.

## Before you start

- Run these commands in WSL.
- Docker is running (`docker info` prints server information).
- Terraform 1.6 or newer is installed (`terraform version`).

From the repository root:

```bash
cd lab1-terraform/terraform
docker pull nginx:stable-alpine
```

Open `main.tf` and keep it visible while you run the commands.

| Block | What it declares |
|---|---|
| `terraform` | Which Terraform version and which provider plugin this folder needs |
| `provider "docker"` | The connection to your local Docker daemon |
| `docker_image.nginx` | The Nginx image Terraform should have available |
| `docker_container.web` | A container named `tf-web`, publishing container port 80 on host port 8080 |

`keep_locally = true` leaves the downloaded image on the machine after `terraform destroy`, so the next apply does not have to pull it again.

## 1. Download the provider

```bash
terraform init
```

`init` creates the `.terraform/` directory and downloads the Docker provider pinned in `main.tf`. Re-run it after you change the `required_providers` block. You do not re-run it for an ordinary edit to a resource.

## 2. Read the plan

```bash
terraform plan
```

The plan changes nothing. Lines marked `+` are resources Terraform will create. You should see `docker_image.nginx` and `docker_container.web`.

This comparison is possible because Terraform keeps a state file, `terraform.tfstate`, next to `main.tf`. The state is Terraform's memory of the real resources it created. Leave that file in this folder. Lab 3 excludes it from git.

## 3. Create the container

```bash
terraform apply
```

Terraform prints the plan again and waits for `yes`.

Open http://localhost:8080 . You should see the Nginx welcome page.

Check the container name:

```bash
docker ps --filter name=tf-web
```

## 4. Change the published port

In `main.tf`, change the host port from `8080` to `8081`:

```hcl
  ports {
    internal = 80
    external = 8081
  }
```

```bash
terraform plan
```

The plan now marks the container with `~`: Terraform will update the existing container. The image resource should show no change.

```bash
terraform apply
```

Reload http://localhost:8081 . Port 8080 should no longer answer.

## 5. Apply again without editing

```bash
terraform apply
```

Terraform reports that there are no changes. The file, the state, and the running container already agree. That second apply is the point of writing infrastructure as code: repeating the command is safe.

## 6. Destroy what this state created

```bash
terraform destroy
```

Confirm with `yes`, then:

```bash
docker ps --filter name=tf-web
```

The `tf-web` container is gone. The Nginx image is still on disk because `keep_locally` is true.

`destroy` only removes objects recorded in this directory's state. It does not remove the containers from Lab 2.

## Done when

- You can point at a `+` line and a `~` line in a plan and say which resource each one refers to.
- A second apply with no edits reports no changes.
- `tf-web` is gone after destroy.

## If you finish early

Add a second `docker_container` resource named `tf-web-2` that publishes host port `8082`. Plan, apply, confirm both ports, then destroy.

## If something fails

| What you see | What to do |
|---|---|
| Apply cannot connect to Docker, and Terraform is running on Windows rather than in WSL | In `main.tf`, set `host = "npipe:////./pipe/docker_engine"` inside `provider "docker"`, then run `terraform init` again |
| The port is already allocated | Pick another `external` port and apply |
| The container name is already in use | `docker rm -f tf-web`, then apply again |
| `terraform plan` says no changes on a fresh terminal | This directory already has a state file from an earlier apply. Continue at step 4 |
