# Lab 11 — A deploy button in GitHub Actions

[Lab guide](LAB.md)

**Date:** 12 December 2026 · **Environment:** GitHub Actions, repository secrets, Ansible, EC2

## Objective

Deploy any published image tag with one click from GitHub Actions, using repository secrets for the SSH key and database password, and prove that a bad tag cannot take the running site down.

## Implementation

- `.github/workflows/deploy.yml` is triggered by `workflow_dispatch` with a `version` input.
- The job writes the SSH key and the database password from repository secrets into files that exist only on the runner, verifies the server with a pinned SSH host key, and runs the same `deploy.yml` playbook from Lab 10.
- The typed version and the secrets reach the shell through `env:` and are used as `"$VERSION"`; user input never becomes part of the command text.
- The playbook pulls the requested image before it touches either container, so an unknown tag fails early.
- GitHub-hosted runners use changing IP addresses, so for this lab I temporarily opened SSH on the security group and restricted it to my `/32` again at the end. In a real company a self-hosted runner or AWS Systems Manager would avoid the open port.

## Results

| Check | Result | Evidence |
|---|---|---|
| Workflow published | Commit `369b70a` added the manual deploy workflow to `main`. | `01-user-deploy-workflow-published.png` |
| Run #1 | Stopped at `Configure SSH` because `SSH_PRIVATE_KEY` was empty. Later steps were skipped; the live site stayed healthy. | `02-user-first-deploy-failed.png` |
| Secrets | `SSH_PRIVATE_KEY` and `DB_PASSWORD` added as repository secrets. | `03-user-repository-secrets.png` |
| Run #2, baseline | Deploying `3bd9fb0` succeeded with `ok=12 changed=0 unreachable=0 failed=0`. | `04-user-hosted-deploy-success.png` |
| v3 release | The checks and image build passed for `5fa9e0f`. Run #3 deployed it with `ok=12 changed=3 failed=0`, and the public page showed `Team Status Board v3`. | `05-user-v3-image-workflow.png`, `06-user-v3-hosted-deploy.png`, `07-user-v3-page-heading.png` |
| Bad tag | Run #4 with `doesnotexist` failed at the image pull with `ok=8 changed=0 failed=1`, before either container task. `/health` still returned `{"mode":"queue","status":"ok"}` and the page still showed v3. | `08-user-bad-tag-run.png`, `09-user-v3-still-healthy.png` |
| SSH closed again | Terraform restored SSH to my `/32` address only: `0 added, 1 changed, 0 destroyed`. | `10-user-ssh-rule-restored.png` |

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| Run #1 failed at `Configure SSH`. | The `SSH_PRIVATE_KEY` secret had not been saved yet, so the job received an empty value. After adding both secrets, run #2 succeeded. |

## Security considerations

- Secrets are encrypted in GitHub, masked in logs, and written only to the temporary runner.
- The runner verifies the server's SSH host key instead of trusting any host.
- The server uses its IAM role for SQS, so the workflow needs no AWS credentials.
- The local Ansible secrets file never entered Git history.
- Opening SSH to everyone was temporary and was reverted in the same session.

## Lessons learned

- `workflow_dispatch` with an input turns a playbook into a deploy button.
- Pulling the image first means a bad tag fails before anything is stopped.
- Every temporary security exception needs a planned and verified rollback.

## Cleanup

Both repository secrets were deleted in Lab 12.

## Conclusion

Any tested image can now be deployed with one click, and a wrong tag fails safely while the running version keeps serving traffic.
