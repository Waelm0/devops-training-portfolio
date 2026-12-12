# Lab 10 — Deploy the app with Ansible

[Lab guide](LAB.md)

**Date:** 12 December 2026 · **Environment:** Ansible, Docker on EC2, GHCR, SQS, RDS

## Objective

Deploy the Status Board to EC2 with Ansible, fail the deployment automatically when the app is unhealthy, keep the database password out of Git, and roll a release forward and back.

## Architecture

Internet → port 80 → `board-web` container → SQS → `board-worker` container → RDS PostgreSQL. Both containers run the same image from GHCR with a pinned tag. The web container submits messages to the queue using the EC2 role; the worker reads them and saves them in the database. `GET /` lists messages from the database.

## Implementation

- `deploy.yml` prepares the server, pulls `ghcr.io/waelm0/status-board:<tag>`, starts `board-web` and `board-worker`, then waits for `/health` to return HTTP 200 and fails the run if it does not.
- The database password lives in `group_vars/web/secrets.yml`, which is Git-ignored and has mode `0600`. Tasks that handle it hide their output.
- The image tag is a variable, so a release or a rollback is just a deploy with a different tag.

```bash
ansible-playbook deploy.yml
curl -s http://$IP/health
curl -s -X POST http://$IP/messages -H "Content-Type: application/json" -d '{"text":"Hello through the queue"}'
ansible web -b -a "docker logs board-worker"
curl -s http://$IP/
```

## Results

| Check | Result | Evidence |
|---|---|---|
| First deploy | Both containers ran `status-board:3bd9fb0`. Recap `ok=11 changed=3 failed=0`; `/health` returned `{"mode":"queue","status":"ok"}`. | `01-user-first-deploy-and-queue-health.png` |
| Message flow | The POST returned `queued`, the worker logged `saved: Hello through the queue`, and the message appeared on the page. | `02-user-message-flow-and-repeat-deploy.png` |
| Repeat deploy | `ok=11 changed=0 failed=0`. | `02-user-message-flow-and-repeat-deploy.png` |
| New release | GitHub Actions tested and published tag `260b566`. Deploying it reported `changed=2 failed=0` and the page showed `Team Status Board v2`. | `03-v2-image-published.md`, `04-user-v2-check-workflow.png`, `05-user-v2-deploy-and-page.png` |
| Rollback | Deploying `3bd9fb0` again reported `changed=2 failed=0`; the health check passed and the original heading returned. | `06-user-rollback-and-original-title.png` |
| Failure is caught | A one-run wrong-password override made `/health` return 503 and the deploy end with `failed=1`. A POST during the failure still returned HTTP 202 `queued`. | `07-user-failed-health-and-queued-message.png` |
| Recovery | A normal deploy restored the correct password with `failed=0`; health was `ok` in queue mode and the message sent during the failure appeared on the page. | `08-user-recovered-health-and-message.png` |

## Errors and troubleshooting

The only failure was the intended one. The wrong password broke the database connection, so `/health` returned 503 and the playbook's health check stopped the deployment instead of reporting success. Because the web container writes to SQS, the message posted during the outage was not lost: the worker saved it once the database connection was fixed.

## Security considerations

- The password is never in Git: `secrets.yml` is ignored, mode `0600`, and its tasks hide their output.
- On the server, the rendered environment file is root-owned with mode `0600`.
- Images are pulled by an immutable commit tag, so the running version is always known.
- The server reaches SQS through its role; no AWS keys exist on it.

## Lessons learned

- A deployment is only successful when the app is healthy, so the health check belongs inside the playbook.
- Rollback is just deploying the previous tag; pinned tags make that safe.
- A queue between the web tier and the database absorbs a short database outage.

## Cleanup

The deployment stayed running for Lab 11 and was removed with the server in Lab 12.

## Conclusion

The app is deployed, verified, versioned, and recoverable from a single playbook, which is exactly what the CI deploy button in Lab 11 will run.
