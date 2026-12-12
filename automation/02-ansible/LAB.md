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
