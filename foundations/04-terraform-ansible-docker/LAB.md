# Terraform and Ansible on local Docker

This lab has two parts: Terraform managing a local container, and Ansible configuring containers started with Compose.

---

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

---

# Lab 2 — Ansible

About 25 minutes. You will start two containers and configure both of them from one playbook.

Ansible connects to each host in an inventory and makes the tasks true. A task describes the end state (`curl` is installed, this file has this content). Running the playbook again, once that state is already true, changes nothing. That property is called idempotency.

## What is in this folder

| Path | Role |
|---|---|
| `docker-compose.yml` | Starts `web1`, `web2`, and a control container that has Ansible installed |
| `target/Dockerfile` | Ubuntu with SSH and Python. Ansible logs in as `ansible` / `ansible` |
| `control/Dockerfile` | Ubuntu with Ansible |
| `ansible/inventory.ini` | The host list. The group name is `web` |
| `ansible/playbook.yml` | The tasks. `hosts: web` selects that group |
| `ansible/ansible.cfg` | Points Ansible at the inventory and turns off the SSH host-key prompt |

The login exists only on this Docker network. The control service sets `ANSIBLE_CONFIG=/work/ansible.cfg` so Ansible still loads that file when the project directory is world-writable. That happens when the repo lives under `/mnt/c` in WSL.

## Before you start

- Run these commands in WSL, from this directory (`lab2-ansible`).
- Docker is running.

The first build installs packages and takes a few minutes.

```bash
cd lab2-ansible
docker compose build
docker compose up -d
docker compose ps
```

`web1`, `web2`, and `control` should be running.

## 1. Reach both hosts

```bash
docker compose exec control ansible-playbook playbook.yml
```

The play header selects the group `web`. The only task so far prints a message on each host. The recap at the bottom should list `web1` and `web2` with `failed=0`.

Ansible reached them by SSH using the names `web1` and `web2`. Those names resolve on the Compose network. The same playbook can target EC2 instances later; the inventory host would be a public IP or DNS name.

## 2. Add two tasks

Edit `ansible/playbook.yml` on the host. The file is mounted into the control container at `/work`, so you do not rebuild the image after an edit.

The new tasks belong under `tasks:`, at the same indentation as the debug task. `hosts`, `become`, and `tasks` are properties of the play. `apt` and `copy` are properties of a task. A task line that starts in the same column as `hosts:` makes Ansible treat it as a play setting, and the run stops with `is not a valid attribute for a Play`.

Replace the comment block with these tasks, so the file looks like this:

```yaml
- name: Configure the web containers
  hosts: web
  become: true
  tasks:
    - name: Confirm Ansible can reach the host
      ansible.builtin.debug:
        msg: "Connected to {{ inventory_hostname }}"

    - name: Install curl
      ansible.builtin.apt:
        name: curl
        state: present
        update_cache: true

    - name: Write the message of the day
      ansible.builtin.copy:
        dest: /etc/motd
        content: "Managed by Ansible on {{ inventory_hostname }}\n"
```

`become: true` runs the tasks with sudo. The image grants that user passwordless sudo so the playbook can write `/etc/motd` and install packages. `update_cache: true` runs `apt-get update` before the install. `{{ inventory_hostname }}` is the name from the inventory, so each host gets its own line.

## 3. Run it, then run it again

```bash
docker compose exec control ansible-playbook playbook.yml
```

The install and the file copy should report `changed`. A typical recap is `ok=3 changed=2 failed=0` on both hosts.

Run the same command once more. Those two tasks should report `ok`, and the recap should show `changed=0`. The debug task is always `ok` because printing a message does not change the host.

## 4. Check the hosts yourself

```bash
docker compose exec web1 cat /etc/motd
docker compose exec web2 cat /etc/motd
docker compose exec web1 curl --version
```

Each motd names that host. `curl --version` prints a version line.

## 5. Clean up

```bash
docker compose down
```

## Done when

- The first playbook run after your edit reports `changed` for the new tasks on both hosts.
- The next run reports `changed=0`.
- `/etc/motd` on `web1` and `web2` contains that host's inventory name.

## If you finish early

Add a task that uses `ansible.builtin.user` to create a user named `trainee` with shell `/bin/bash` and `state: present`. Run the playbook twice.

## If something fails

| What you see | What to do |
|---|---|
| `skipping: no hosts matched`, or a warning that `/work` is world-writable and `ansible.cfg` was ignored | Confirm the control service in `docker-compose.yml` sets `ANSIBLE_CONFIG: /work/ansible.cfg`, then `docker compose up -d` and run the playbook again |
| `is not a valid attribute for a Play` pointing at `Install curl` | Indent that task under `tasks:`, in line with the debug task. Use the full file in step 2 as the pattern |
| `UNREACHABLE` on the first run | sshd has just started. Wait a few seconds and run the same command again |
| `apt` fails | The container has no route to the internet. Fix the Docker network, then run the playbook again. `update_cache: true` has to stay on the install task |
| Dockerfile build fails with `$'\r'` | Save the Dockerfile with Unix line endings (LF) and build again |
