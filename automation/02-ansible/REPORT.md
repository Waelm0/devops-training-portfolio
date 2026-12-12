# Lab 2 — Ansible

[Lab guide](LAB.md)

**Date:** 19 November 2026 · **Environment:** macOS, Docker Compose (one control container and two SSH targets)

## Objective

Configure two hosts with one playbook, prove that Ansible can reach both, and show that a second run of the same playbook changes nothing.

## Architecture

Docker Compose starts three containers on the `ansible_lab` network: `control` runs Ansible, and `web1` and `web2` run an SSH server. The inventory lists `web1` and `web2` in the `web` group, and the playbook runs from inside `control`.

## Implementation

- Built the `automation-lab-control` and `automation-lab-target` images and started the stack with `docker compose up -d`.
- Confirmed all three containers were running with `docker compose ps -a`.
- Extended the playbook with two tasks: install `curl` and write a message of the day containing each host's inventory name.
- Ran the playbook from the control container, then ran it again.

```bash
docker compose build
docker compose up -d
docker compose ps -a
docker compose exec control ansible-playbook playbook.yml
docker compose exec control ansible-playbook playbook.yml   # second run
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Stack | `control`, `web1`, and `web2` were up; the targets listened on SSH port 22. | `ansibleindocker.png` |
| Connectivity | The first task printed `Connected to web1` and `Connected to web2`. | `ansibleindocker.png` |
| First run | `Install curl` and `Write the message of the day` reported `changed` on both hosts. Recap: `ok=4 changed=2 unreachable=0 failed=0` for each host. | `ansibleindocker.png` |
| Repeat run | The same playbook later reported `changed=0 failed=0` on both hosts, after the Nginx tasks were added in Lab 3. | `09-ansible-confirmation.png` |

## Errors and troubleshooting

No errors occurred. Both hosts were reachable on the first attempt.

## Security considerations

The targets are local containers on a private Compose network, so the lab exposes nothing outside the machine.

## Lessons learned

- An inventory names the hosts, the playbook describes the desired state, and Ansible connects over SSH to apply it.
- Modules such as `apt` and `copy` check the current state first, so a second run reports `changed=0` when nothing needs to change. That is idempotency.

## Cleanup

The same containers were reused in Lab 3. The Lab 12 leftover check confirmed that no containers from Labs 1, 2, and 4 remained.

## Conclusion

One playbook configured two hosts identically and was safe to run repeatedly. Lab 9 applies the same approach to a real EC2 server.
