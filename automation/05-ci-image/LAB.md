# Lab 5 — Test and package the app in GitHub

About 45 to 60 minutes. You will make GitHub run the app's tests on every push, and publish a Docker image only when the tests pass.

Lab 3 used GitHub Actions to check files. This workflow does real work: it tests the app, then builds the image from Lab 4 and stores it in **GitHub Container Registry** (GHCR), GitHub's place for Docker images. Later labs pull this image onto a server.

## What is in this folder

| Path | What you do with it |
|---|---|
| `.github/workflows/app-image.yml` | Copy to the repository root. GitHub only runs workflows from there |

The workflow expects the layout from Lab 3, with the Lab 4 folder in the same repository:

```text
.github/workflows/app-image.yml
lab4-docker/app/
```

The `check.yml` workflow from Lab 3 can stay where it is. Both workflows run on every push.

## Before you start

- Lab 4 is done: `app/Dockerfile` is finished and `docker build` works.
- The repository from Lab 3 exists on GitHub and your local copy can push to it.

## 1. Copy the workflow to the root

From the repository root, in WSL:

```bash
mkdir -p .github/workflows
cp lab5-ci-image/.github/workflows/app-image.yml .github/workflows/app-image.yml
```

## 2. Read the workflow before you push it

Open `.github/workflows/app-image.yml`.

- **Two jobs.** `test` installs the packages and runs `pytest`. `image` builds and pushes the image.
- **`needs: test`.** `image` starts only after `test` succeeds. If a test fails, no image is published. This is the main idea of the lab.
- **`if: ...`.** The image is built only for a push to the default branch. A pull request runs the tests but publishes nothing.
- **`permissions: packages: write`.** A workflow gets a temporary token called `GITHUB_TOKEN`, with only the rights you list. This job needs the right to write packages.
- **The login step.** It uses the same `docker login` command you would type yourself. The token is passed as an environment variable and is never written into the file. You create no secret of your own for this lab.
- **Two tags.** `latest` moves every time you push. The short commit id (for example `3f9a2c1`) never changes and points to exactly one build. The deploy labs use the commit id, so you always know which code is running.
- **The `lowercase` line.** GHCR image names must be lowercase, and a GitHub user name may have capitals.
- **The `--label` line.** It links the image to your repository, which lets this workflow update the image on later pushes.

## 3. Push and watch it run

```bash
git add .github lab4-docker lab5-ci-image
git status
```

`git status` should not list `__pycache__` or `.pytest_cache`. Commit and push to the default branch.

On GitHub, open the **Actions** tab, then the `app-image` run. You should see `test` turn green, then `image` start and turn green. Open the `image` job and read the last step. The run summary shows the pushed image name and tag. Write down the tag; you need it in Lab 10.

## 4. Find the image and make it public

On your GitHub repository page, look in the right-hand column for **Packages** and open `status-board`. If it does not appear there, open your profile, then the **Packages** tab.

A new package is private. In Lab 10 a server will pull it with no login, so make it public:

**Package settings → Danger Zone → Change visibility → Public.**

The image only contains the app code. It has no passwords in it, which is the rule for any image you make public.

## 5. Run the published image on your machine

Replace `YOUR-USER` and `TAG`:

```bash
docker pull ghcr.io/YOUR-USER/status-board:TAG
docker run -d --rm --name board-ci -p 8002:8000 ghcr.io/YOUR-USER/status-board:TAG
curl -i localhost:8002/health
docker rm -f board-ci
```

`/health` returns `503` again, because there is no database next to it. The point is that the image GitHub built runs on your machine.

## 6. Break a test on purpose

In `lab4-docker/app/test_app.py`, change the expected status in `test_message_without_text_is_rejected` from `400` to `200`. Commit and push.

In the Actions tab the `test` job turns red and the `image` job is skipped. No new image was published. Open the failed `test` job and find the line from `pytest` that names the failing test.

Now change the number back to `400`, commit, and push. The run turns green and a new image tag appears.

## Done when

- A run of `app-image` shows `test` and `image` both green.
- You can see the `status-board` package on GitHub with a tag equal to a commit id, and `docker pull` works for it.
- You have seen a run where `test` failed and `image` was skipped.
- You can explain in one sentence why the deploy uses the commit id and not `latest`.

## If you finish early

Run the tests on two Python versions with a matrix. In the `test` job, add this under `runs-on`:

```yaml
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]
```

and change the setup step to `python-version: ${{ matrix.python-version }}`. The `test` job now runs twice, and `image` waits for both.

## If something fails

| What you see | What to do |
|---|---|
| The `app-image` workflow never starts | The file is not at `.github/workflows/app-image.yml` on the default branch. Repeat step 1 and push |
| `test` fails with `No such file or directory` for `lab4-docker/app` | The folder is not in the repository. Run `git add lab4-docker`, commit, and push |
| `image` fails at the login with `denied` or `permission_denied: write_package` | The job needs `permissions: packages: write`. In the repository **Settings → Actions → General → Workflow permissions**, make sure workflows are allowed to run, then run it again |
| `image` fails at the push with `denied` | The package already exists and is not linked to this repository. On the package page, open **Package settings** and under **Manage Actions access** add this repository with **Write** |
| `docker pull` says `unauthorized` or `not found` | The package is still private (step 4), or the tag is wrong. Compare it with the Actions summary |
| `docker build` fails in CI but worked in Lab 4 | Your `Dockerfile` has a Windows line ending or a missing line. Compare it with the Lab 4 readme, then push the fix |
