# Lab 9 — Prepare the server with Ansible

[Lab guide](LAB.md)

**Date:** 12 December 2026 · **Environment:** Ansible on macOS, Ubuntu 24.04 EC2 host `board`

## Objective

Configure the real EC2 server with Ansible: Docker, log rotation, the app folder, and the app's environment file. Use handlers, templates, and group variables, preview a change with `--check --diff`, and prove the playbook is idempotent.

## Implementation

- `inventory.ini` lists the host `board` in the `web` group.
- `group_vars/web/main.yml` holds the queue URL and database endpoint taken from the Terraform outputs.
- `playbook.yml`:
  - writes the Docker log configuration (`max-size`, `max-file`) and notifies a handler that restarts Docker once at the end of the play;
  - adds `ubuntu` to the `docker` group;
  - creates `/opt/status-board`;
  - renders `board.env` from `templates/board.env.j2`.

```bash
ansible-galaxy collection install -r requirements.yml
ansible web -m ping
ansible-playbook playbook.yml
ansible-playbook playbook.yml                 # repeat
ansible-playbook playbook.yml --check --diff  # preview 10m -> 20m
ansible-playbook playbook.yml                 # apply
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Connection | After fixing folder permissions, the host returned `pong`. The starter playbook finished with `ok=3 changed=1 failed=0`; Docker 29.1.3 was installed. | `02-user-ping-and-docker-starter.png` |
| First full run | `ok=8 changed=5 failed=0`: four configuration tasks plus the Docker restart handler. The server file showed `max-size: 10m` and `max-file: 3`. | `03-user-full-playbook-and-log-limit.png` |
| App settings and Docker | `board.env` held the region, queue URL, database endpoint, database name, and user. Docker pulled and ran `hello-world`. | `04-user-env-and-docker-hello-world.png` |
| Repeat run | `ok=7 changed=0 failed=0`. | `05-user-idempotent-run.png` |
| Preview | `--check --diff` showed `10m` changing to `20m`; the file on the server still said `10m` afterwards. | `06-user-check-diff-and-unchanged-log-limit.png` |
| Apply and final repeat | `changed=2` (the file and one handler restart); the server showed `20m`; the final run reported `changed=0 failed=0`. | `07-user-log-limit-applied-and-repeat.png` |

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| Ansible ignored `ansible.cfg` and found no hosts in the `web` group. | Ansible refuses to load a config file from a world-writable directory. I removed group and other write permission from the lab's Ansible folder and files, and the inventory loaded. (`01-user-ansible-config-skipped.png`) |

## Security considerations

- The rendered `board.env` is owned by root with mode `0600`.
- Database host and queue URL live in group variables; the database password is kept for the separate, Git-ignored secrets file in Lab 10.
- Docker log rotation prevents logs from filling the disk.

## Lessons learned

- Handlers run once at the end of the play and only when a task actually changed something.
- `--check --diff` shows exactly what would change without touching the server.
- A clean repeat run (`changed=0`) is the proof that a playbook describes a state, not a list of commands.

## Cleanup

The configured server was kept for the deployment labs and destroyed in Lab 12.

## Conclusion

The server is now prepared entirely from code and can be rebuilt the same way at any time, ready for the app deployment in Lab 10.
