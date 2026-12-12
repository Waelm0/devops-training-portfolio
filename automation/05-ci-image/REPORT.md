# Lab 5 — Build and publish the image in CI

[Lab guide](LAB.md)

**Date:** 1 December 2026 · **Environment:** GitHub Actions, GitHub Container Registry (GHCR), Docker Desktop on Apple Silicon

## Objective

Run the Status Board tests on every push and publish a Docker image to GHCR only when the tests pass. Prove that a failing test blocks publishing and that fixing it produces a new image tag.

## Implementation

- Created the `automation-training` GitHub repository and pushed the lab code.
- Added `.github/workflows/app-image.yml` with two jobs:
  - `test` installs the Python 3.12 dependencies and runs `pytest` in `lab4-docker/app`.
  - `image` has `needs: test`, runs only for pushes to the default branch, builds the Lab 4 image, and pushes `ghcr.io/waelm0/status-board` tagged with `latest` and the seven-character commit ID.
- Granted `packages: write` to `GITHUB_TOKEN` for the image job only.
- Made the GHCR package public so the server in later labs can pull it without credentials.

## Results

| Check | Result | Evidence |
|---|---|---|
| Repository setup | Local repository initialised, files staged, and the GitHub repository created. | `01-user-local-repo-setup.png`, `02-user-github-new-repo-form.png` |
| First run | `check` and `app-image` succeeded on commit `50e27f2`; pytest reported 5 passed and the image job pushed both tags. | `04-user-actions-overview.png`, `05-user-commit-workflow.png`, `05-user-pytest-pass.png`, `05-user-image-job-success.png`, `06-user-image-push-tags.png` |
| Package visibility | `status-board` appeared in GHCR as private; I changed it to public. | `07-user-private-package.png`, `07-user-package-still-private.png`, `08-user-public-package.png` |
| Pull and run on my Mac | The default ARM64 pull failed with no matching manifest. An explicit `--platform linux/amd64` pull succeeded, Gunicorn listened on port 8000, and `/health` returned the expected HTTP 503 without a database. | `09-user-arm64-pull-error.md`, `10-user-amd64-image-run.png` |
| Failing test blocks publishing | On commit `f6ef153` I changed the expected empty-message status from 400 to 200. Pytest reported 4 passed, 1 failed, and the `image` job was skipped. | `11-user-failed-test-image-skipped.png`, `12-user-pytest-intentional-failure.png` |
| Recovery | Restoring the assertion on commit `3bd9fb0` made both jobs pass; the summary reported `Pushed ghcr.io/waelm0/status-board:3bd9fb0`. | `13-user-recovery-run-image-pushed.png` |

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| `docker pull` failed on my Mac with “no matching manifest for linux/arm64”. | The GitHub-hosted Ubuntu runner builds an AMD64 image only. `--platform linux/amd64` runs it through emulation; a native ARM image would need a multi-platform build. |
| `/health` returned 503 during the standalone run. | Expected: no PostgreSQL container was running beside it. |
| Node.js 20 deprecation warnings in the recovery run. | Warnings from the action versions only; both jobs completed successfully. |

## Security considerations

- The workflow uses the built-in `GITHUB_TOKEN` with the smallest permission it needs; no personal token is stored.
- The package is public on purpose, so it contains only the application image and no secrets.

## Lessons learned

- `needs: test` is what stops a broken build from being published.
- Deployments should use a commit tag such as `3bd9fb0`, which always means one specific build. `latest` moves.

## Cleanup

No container was left running after the local check. The public package was deleted in Lab 12.

## Conclusion

Every push to `main` now produces a tested, traceable image, and a failing test reliably prevents publishing.
