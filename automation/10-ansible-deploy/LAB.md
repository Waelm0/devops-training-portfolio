# Lab 10 — Deploy the app with Ansible

About 60 minutes. You will run the Docker image from Lab 5 on the server, as a web container and a worker container, and let Ansible check that the app is healthy before it calls the deploy a success.

At the end of this lab the whole story works for real: a message posted to the server goes into SQS (through the server's **role**, with no keys), a worker picks it up, saves it in RDS, and the page shows it.

Work in `lab9-ansible-server/ansible`. This lab adds a file there. This folder (`lab10-ansible-deploy`) holds this readme and the starter `deploy.yml`.

## Before you start

You need these from the earlier labs:

- The server, the queue and the database are running (Labs 6 to 8).
- `ansible web -m ping` works from `lab9-ansible-server/ansible` (Lab 9). Run `source ~/ansible-venv/bin/activate` and `export ANSIBLE_CONFIG=$PWD/ansible.cfg` if this is a new terminal.
- The image name and tag from Lab 5. The image is `ghcr.io/YOUR-USER/status-board`, with your user name in lowercase. The tag is the short commit id (for example `3f9a2c1`) shown in the Actions summary.
- The database password you chose in Lab 8.

## 1. Copy the deploy playbook

```bash
cd lab9-ansible-server/ansible
cp ../../lab10-ansible-deploy/deploy.yml .
```

## 2. Add the variables and the secret

Add two lines to the end of `group_vars/web/main.yml`:

```yaml
app_image: ghcr.io/YOUR-USER/status-board
app_version: TAG
```

Create a **new** file `group_vars/web/secrets.yml` for the password:

```yaml
db_password: "PASTE-THE-LAB-8-PASSWORD-HERE"
```

The `.gitignore` in the `ansible` folder lists this file, so `git add` skips it. Check with `git status` before you commit: `secrets.yml` must not appear. Putting the password into a separate file from the other variables is what makes that possible.

The app needs the password in its settings file. Add one line to the end of `templates/board.env.j2`:

```text
DB_PASSWORD={{ db_password }}
```

The settings file now holds a secret. In `playbook.yml`, change the last task so only root can read the file and the password stays out of Ansible's output:

```yaml
    - name: Write the app settings
      ansible.builtin.template:
        src: board.env.j2
        dest: /opt/status-board/board.env
        mode: "0600"
      no_log: true
```

`mode: "0600"` means only the owner (root) can read it. `no_log: true` stops Ansible from printing the task's details, which would otherwise include the password in `--diff` output and in CI logs.

## 3. Read the deploy playbook

Open `deploy.yml`.

| Part | What it does |
|---|---|
| `import_playbook: playbook.yml` | Runs the Lab 9 playbook first. A deploy always makes sure the server is prepared. It is fast, because it reports `changed=0` when nothing differs |
| `docker_container` | Declares a container that should exist and run, like `docker run`. Ansible compares what you ask for with what is running and acts only on a difference |
| `image: "{{ app_image }}:{{ app_version }}"` | The exact image build to run |
| `restart_policy: unless-stopped` | Docker starts the container again after a crash or a server reboot |
| `published_ports: "80:8000"` | Port 80 on the server goes to port 8000 in the container |
| `env_file` | The settings file written in Lab 9. It carries the queue URL and the database host and password |

## 4. Add the worker and the health check

Replace the comment block at the bottom of `deploy.yml` with these two tasks. The whole file should look like this:

```yaml
- ansible.builtin.import_playbook: playbook.yml

- name: Deploy the Team Status Board
  hosts: web
  become: true
  tasks:
    - name: Run the web container
      community.docker.docker_container:
        name: board-web
        image: "{{ app_image }}:{{ app_version }}"
        state: started
        restart_policy: unless-stopped
        published_ports:
          - "80:8000"
        env_file: /opt/status-board/board.env

    - name: Run the worker container
      community.docker.docker_container:
        name: board-worker
        image: "{{ app_image }}:{{ app_version }}"
        command: python worker.py
        state: started
        restart_policy: unless-stopped
        env_file: /opt/status-board/board.env

    - name: Wait until the app is healthy
      ansible.builtin.uri:
        url: http://localhost/health
        status_code: 200
      register: health
      retries: 10
      delay: 3
      until: health.status == 200
```

The worker uses the **same image** as the web container with a different command. It publishes no port, because nobody connects to it; it reaches out to the queue.

The last task is the one that matters. `uri` calls `/health` on the server itself. The app answers `200` only when it can reach its database. `retries` and `delay` give the container up to 30 seconds to start. If `/health` never answers `200`, the task fails and so does the whole run. A deploy that ends green while the app is down is worse than a deploy that fails.

## 5. Deploy

```bash
ansible-playbook deploy.yml
```

The first part is the Lab 9 playbook (mostly `ok`, but `changed` for the settings file, which now has a password). Then the two containers are created. The first run pulls the image. The recap should show `failed=0`.

Look at what is running:

```bash
ansible web -b -a "docker ps"
```

Now use the system, from your laptop:

```bash
IP=$(terraform -chdir=../../lab6-server/terraform output -raw public_ip)
curl -s http://$IP/health
curl -s -X POST http://$IP/messages -H "Content-Type: application/json" -d '{"text":"Hello through the queue"}'
sleep 5
curl -s http://$IP/
```

What each answer proves:

1. `/health` returns `"mode":"queue"`: the app got the queue address and is in queue mode, and the database answered.
2. The POST returns `"status":"queued"` (HTTP 202). The message went to SQS using the server's role.
3. The page lists the message. The worker took it from the queue and saved it in RDS.

Read the worker's log:

```bash
ansible web -b -a "docker logs board-worker"
```

You should see `saved: Hello through the queue`. Open `http://THE-IP/` in a browser as well.

## 6. Deploy again

```bash
ansible-playbook deploy.yml
```

Everything reports `ok` and the recap shows `changed=0`. Nothing was restarted. The deploy is safe to repeat.

## 7. Release a new version, and go back

1. In `lab4-docker/app/app.py`, change both `<h1>Team Status Board</h1>` strings to `<h1>Team Status Board v2</h1>`.
2. Commit and push. Wait until the `app-image` run is green (Lab 5), and read the new tag in its summary.
3. Put the new tag in `app_version` in `group_vars/web/main.yml`.
4. Run `ansible-playbook deploy.yml`.

Only the two container tasks show `changed`. The page now says `v2`. The old image tag still exists, so going back is one edit: put the previous tag in `app_version` and run the playbook again. You can roll back because every build has its own unchanging tag, which is why Lab 5 tagged with the commit id and not only `latest`.

## 8. Make it fail on purpose

In `group_vars/web/secrets.yml`, change the password to a wrong value. Run the deploy.

The settings file changes, so Ansible recreates both containers. The health task then prints `FAILED - RETRYING` ten times and the run ends in an error. Read why:

```bash
ansible web -b -a "docker logs board-web"
```

You should see `password authentication failed`. Post a message while it is broken:

```bash
curl -s -X POST http://$IP/messages -H "Content-Type: application/json" -d '{"text":"Sent while the database was unreachable"}'
```

The POST succeeds with `queued`: the web container only needs the queue for that. Now fix the password and deploy again. The run goes green, and a few seconds later the message appears on the page. The queue kept it while the database was out of reach, which is the reason for having a queue.

## Done when

- `ansible-playbook deploy.yml` ends with `failed=0`, and a second run shows `changed=0`.
- `curl http://IP/health` shows `"mode":"queue"`.
- A message you post appears on the page, and the worker log shows it.
- You deployed a new tag, saw `v2` on the page, and rolled back by editing one line.
- A wrong password made the deploy fail at the health check, and the right one fixed it.
- `git status` does not list `group_vars/web/secrets.yml`.

## If you finish early

**Encrypt the secret with Ansible Vault.** A secret on your disk in plain text is still a risk.

```bash
ansible-vault encrypt group_vars/web/secrets.yml
cat group_vars/web/secrets.yml
ansible-playbook deploy.yml --ask-vault-pass
```

The file now holds unreadable text and Ansible decrypts it in memory when you give the vault password. `ansible-vault view group_vars/web/secrets.yml` shows it again. For Lab 11, keep this in mind: the pipeline needs the vault password as well.

**See IAM from the application's side.** In Lab 6's Terraform folder, remove `"sqs:SendMessage",` from `iam.tf` and apply. Post a message to the server. The request fails with a server error, and `ansible web -b -a "docker logs board-web"` shows `AccessDenied` for `sqs:SendMessage`. Add the line back and apply again. The app needed no change, because the permissions live in the role.

## If something fails

| What you see | What to do |
|---|---|
| `'app_image' is undefined` or `'db_password' is undefined` | The lines or the file from step 2 are missing. `secrets.yml` must be in `group_vars/web/` |
| `couldn't resolve module/action 'community.docker.docker_container'` | Run `ansible-galaxy collection install -r requirements.yml` in the `ansible` folder |
| `Failed to import the required Python library (Docker SDK for Python)` | `python3-docker` is missing on the server. The Lab 9 playbook installs it; run `ansible-playbook playbook.yml` |
| `Error pulling image ... not found` or `unauthorized` | The image name or tag is wrong, or the package is still private (Lab 5, step 4). Check them against the Actions summary and the GitHub package page |
| The health task fails with `Connection refused` | The container is not running. `ansible web -b -a "docker ps -a"` and `docker logs board-web` show why |
| The health task fails with `503` | The app is up but cannot reach the database. Check `db_host` and the password, and that the database is `available` (Lab 8) |
| The worker log shows `Unable to locate credentials` | The container cannot reach the server's role. Check that the instance profile is attached (Lab 7) and `http_put_response_hop_limit = 2` in `server.tf` (Lab 6) |
| The worker log shows `AccessDenied` | The role's policy does not allow the call, or `queue_url` points to another queue. Compare the URL in `group_vars` with `terraform output queue_url` |
| The page is empty although the POST said `queued` | Check `docker logs board-worker`. The queue and the database are probably fine; the worker reports its error there |
