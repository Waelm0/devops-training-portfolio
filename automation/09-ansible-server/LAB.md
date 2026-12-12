# Lab 9 — Prepare the server with Ansible

About 60 minutes. You will use Ansible to turn the plain Ubuntu server from Lab 6 into one that can run containers, with the app's settings already on it.

Terraform and Ansible do different jobs. **Terraform creates things** (a server, a queue, a database). **Ansible configures what is inside** a machine (packages, files, services). In Lab 2 Ansible talked to containers on your laptop. Here it talks over the internet to a real server, using the SSH key from Lab 6. Two differences matter:

- The server has **systemd**, so the `service` module works. In Lab 3 you had to start Nginx with `command` because the containers had no systemd.
- The settings the server needs (the queue address, the database address) come from Terraform. You copy them from `terraform output` into one Ansible variables file.

## What is in this folder

| Path | Role |
|---|---|
| `ansible/ansible.cfg` | Points Ansible at the inventory and turns off the SSH host-key prompt, as in Lab 2 |
| `ansible/inventory.ini` | The host list. One server, in the group `web`, reached as the user `ubuntu` with your key. **You fill in the IP** |
| `ansible/group_vars/web/main.yml` | Variables for every host in the group `web`. **You fill in two values** |
| `ansible/templates/board.env.j2` | A template for the app's settings file |
| `ansible/requirements.yml` | The extra Ansible collection Lab 10 needs (`community.docker`) |
| `ansible/playbook.yml` | The tasks. Two are written; **you add four tasks and a handler** |

A **template** is a file with `{{ ... }}` gaps. Ansible fills the gaps with variables for each host and writes the result to the server.

## Before you start

- The server from Lab 6 is running, with the queue (Lab 7) and the database (Lab 8). If you destroyed them, go to `lab6-server/terraform`, set `TF_VAR_db_password` again (Lab 8, step 1) and run `terraform apply`.
- Run these commands in WSL, from the repository root.

## 1. Install Ansible in WSL

Lab 2 used a control container. Here you install Ansible directly, in its own Python environment:

```bash
sudo apt-get update
sudo apt-get install -y python3-venv
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
pip install ansible-core
ansible --version
```

In every new terminal, run `source ~/ansible-venv/bin/activate` first.

Now install the collection and move into the folder. Because the repository lives under `/mnt/c`, WSL treats the folder as world-writable and Ansible would ignore `ansible.cfg`. This variable tells it to use the file anyway:

```bash
cd lab9-ansible-server/ansible
export ANSIBLE_CONFIG=$PWD/ansible.cfg
ansible-galaxy collection install -r requirements.yml
```

## 2. Fill in the inventory and variables

Print the values from Terraform:

```bash
terraform -chdir=../../lab6-server/terraform output
```

Put them in two files:

- In `inventory.ini`, replace `REPLACE_WITH_SERVER_IP` with `public_ip`.
- In `group_vars/web/main.yml`, replace `REPLACE_WITH_QUEUE_URL` with `queue_url` and `REPLACE_WITH_DB_HOST` with `db_host`.

Ansible loads every file in `group_vars/web/` for every host in the group `web`. Neither value is a secret. The database **password** is not in this file; Lab 10 handles it.

## 3. Reach the server

```bash
ansible web -m ping
```

`ping` here is an Ansible module, not the network tool. It logs in over SSH and checks that Python works. You should see `"ping": "pong"` and `SUCCESS`. This is the check to run first whenever something fails later.

## 4. Run the two tasks that exist

```bash
ansible-playbook playbook.yml
```

Read the first lines of the playbook. It installs `docker.io` (Ubuntu's Docker package) and `python3-docker` (the library Ansible uses to control Docker), then starts Docker. The recap should show `changed=2` (the install and the service start; the first run also reports the fact-gathering task as `ok`). Check it:

```bash
ansible web -a "docker --version"
```

## 5. Add the rest

In `playbook.yml`, replace the comment block at the bottom with the tasks below, and add the `handlers:` section at the end. The whole file should look like this:

```yaml
- name: Prepare the server
  hosts: web
  become: true
  tasks:
    - name: Install Docker and the Python Docker library
      ansible.builtin.apt:
        name:
          - docker.io
          - python3-docker
        state: present
        update_cache: true

    - name: Start Docker and start it at boot
      ansible.builtin.service:
        name: docker
        state: started
        enabled: true

    - name: Limit the size of container logs
      ansible.builtin.copy:
        dest: /etc/docker/daemon.json
        content: |
          {
            "log-driver": "json-file",
            "log-opts": {
              "max-size": "{{ docker_log_size }}",
              "max-file": "3"
            }
          }
      notify: Restart Docker

    - name: Let the ubuntu user run Docker commands
      ansible.builtin.user:
        name: ubuntu
        groups: docker
        append: true

    - name: Create the app folder
      ansible.builtin.file:
        path: /opt/status-board
        state: directory
        owner: ubuntu
        mode: "0755"

    - name: Write the app settings
      ansible.builtin.template:
        src: board.env.j2
        dest: /opt/status-board/board.env
        mode: "0644"

  handlers:
    - name: Restart Docker
      ansible.builtin.service:
        name: docker
        state: restarted
```

| Part | What to notice |
|---|---|
| Log limit | Without a limit, a container's log file grows until the disk is full. This is a real incident cause. The copy task writes a Docker settings file; the size comes from `docker_log_size` in `group_vars` |
| `notify: Restart Docker` | A **handler** runs only when the task that notifies it reports `changed`, and only once, at the end of the play. Docker restarts only when its settings actually changed |
| `groups: docker`, `append: true` | Adds the user to the group without removing its other groups. Without `append` Ansible would replace the whole list |
| `file` with `state: directory` | Creates the folder and sets its owner and permissions |
| `template` | Reads `templates/board.env.j2`, fills the `{{ }}` gaps and writes the result to the server |

## 6. Run it and check the result

```bash
ansible-playbook playbook.yml
```

Expect `changed` on the four new tasks and a `RUNNING HANDLER [Restart Docker]` line at the end. Check the files on the server:

```bash
ansible web -a "cat /etc/docker/daemon.json"
ansible web -a "cat /opt/status-board/board.env"
ansible web -b -a "docker run --rm hello-world"
```

The settings file shows your queue URL and database host. `hello-world` pulls a tiny image and prints a message, which proves Docker works and the server can reach the internet.

## 7. Run it again

```bash
ansible-playbook playbook.yml
```

The recap shows `changed=0` and the handler does not run. This is the same idempotency you saw in Lab 2, now on a real server.

## 8. See a change before you make it

Edit `group_vars/web/main.yml` and change `docker_log_size` from `10m` to `20m`. Now run the playbook with two extra options:

```bash
ansible-playbook playbook.yml --check --diff
```

`--check` makes Ansible **pretend**. It reports what it would change but changes nothing. `--diff` prints the difference for each file, with `-` for the old line and `+` for the new one. You should see `"max-size": "10m"` replaced by `"20m"` in `/etc/docker/daemon.json`, and no change on the server yet:

```bash
ansible web -a "cat /etc/docker/daemon.json"
```

It still says `10m`. This is how you review a change to a real server before you apply it. Now run it for real:

```bash
ansible-playbook playbook.yml
```

`changed=1`, and the handler restarts Docker once. Run it a last time to see `changed=0`.

## Done when

- `ansible web -m ping` answers `pong`.
- The first run after step 5 reports `changed` for the new tasks, and the next run reports `changed=0`.
- `/opt/status-board/board.env` on the server holds your queue URL and database host.
- A `--check --diff` run showed the new log size without changing the server, and the real run changed it.
- You can explain in one sentence when a handler runs.

## If you finish early

See what Ansible knows about the server:

```bash
ansible web -m setup -a "filter=ansible_distribution*"
```

Those are **facts**. Use one of them, such as `{{ ansible_distribution_release }}`, in the message of a `debug` task, and run the playbook.

## If something fails

| What you see | What to do |
|---|---|
| `ansible web -m ping` says `UNREACHABLE` and `Connection timed out` | Your IP changed, or the IP in `inventory.ini` is wrong. Compare it with `terraform output public_ip`, and see Lab 6 (`my_ip_cidr`) |
| `Permission denied (publickey)` | `ansible_user` must be `ubuntu`, and the key must be `~/.ssh/status-board`. Check `ls -l ~/.ssh/status-board` |
| `WARNING: ... world writable directory ... ignoring ansible.cfg` | Run `export ANSIBLE_CONFIG=$PWD/ansible.cfg` from the `ansible` folder |
| `[WARNING]: Unable to parse ... inventory` or `Could not match supplied host pattern` | Run the command from the `ansible` folder, and check that `inventory.ini` still starts with `[web]` |
| `is not a valid attribute for a Play` | A task is indented at the play level. Compare with the file in step 5 |
| `apt` fails with `Could not get lock` | The server is still running its own first-boot updates. Wait a minute and run the playbook again |
| `Failed to connect to the host via ssh ... Host key verification failed` | The server was rebuilt. Run `ssh-keygen -R THE-IP` and try again |
| The playbook stops with `'docker_log_size' is undefined` | The variables file is missing or in the wrong place. It must be `group_vars/web/main.yml` next to `inventory.ini` |
