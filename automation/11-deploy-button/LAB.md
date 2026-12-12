# Lab 11 — A deploy button in GitHub Actions

About 60 minutes. You will add a workflow that deploys the app when someone clicks **Run workflow** and types an image tag. After that, nobody has to deploy from a laptop.

Deploying from a laptop has problems: it depends on one person's tools, files and passwords, and nobody else can see what happened. A workflow runs the same steps on a clean machine every time, and its log shows who ran it and what changed. This workflow does not build anything. Lab 5 already builds and tests the image. This one takes a tag from Lab 5 and deploys it, using the Ansible files from Labs 9 and 10.

```text
push  ->  tests  ->  image with a tag   (Lab 5)
                          |
              you click "Run workflow", enter the tag
                          |
                       Ansible deploy   (this lab)  ->  the server
```

## What is in this folder

| Path | What you do with it |
|---|---|
| `.github/workflows/deploy.yml` | Copy to the repository root |

The workflow expects this layout:

```text
.github/workflows/deploy.yml
lab9-ansible-server/ansible/        with deploy.yml from Lab 10 inside
```

## Before you start

- The deploy from Lab 10 works from your laptop.
- The repository on GitHub holds Labs 4 to 10, and the `app-image` workflow from Lab 5 has produced at least one image tag.

## 1. Let GitHub reach the server

The workflow connects to the server over SSH from a GitHub machine. These machines have addresses that change from run to run, and no way to know them in advance. The firewall from Lab 6 only allows **your** IP on port 22, so the workflow could never connect.

For this lab, open SSH to everyone. In `lab6-server/terraform/terraform.tfvars` change:

```hcl
my_ip_cidr = "0.0.0.0/0"
```

```bash
cd lab6-server/terraform
terraform plan
terraform apply
cd ../..
```

The plan shows a single `~` on the security group. The server still accepts only your key, because Ubuntu on AWS does not allow SSH passwords. Even so, this is a lab shortcut. In a real company the options are a self-hosted runner inside the network, or a way to connect that needs no open port (AWS Systems Manager Session Manager). Lab 12 closes the rule again when you destroy everything.

## 2. Store the two secrets

The workflow needs two things it must not have in the repository: the SSH private key and the database password. GitHub keeps them as **secrets**. A secret is encrypted, never shown again after you save it, and hidden in the logs.

On GitHub, open the repository, then **Settings → Secrets and variables → Actions → New repository secret**. Create:

| Name | Value |
|---|---|
| `SSH_PRIVATE_KEY` | The whole content of `~/.ssh/status-board`, from the `-----BEGIN` line to the `-----END` line. Show it with `cat ~/.ssh/status-board` |
| `DB_PASSWORD` | The database password from Lab 8, exactly as you typed it. It must not contain `"` or `\`, because the workflow writes it into a YAML file |

You do not need an AWS key anywhere. The pipeline never calls AWS. It only logs in to the server. The server uses its own role to reach the queue. Check the table in Lab 7: GitHub's identity is the SSH key, nothing else.

## 3. Read the workflow

Copy it, then open it:

```bash
cp lab11-deploy-button/.github/workflows/deploy.yml .github/workflows/deploy.yml
```

| Part | What it does |
|---|---|
| `on: workflow_dispatch` with `inputs` | The workflow starts only when someone presses the button. The `version` input appears as a text box |
| `working-directory: lab9-ansible-server/ansible` | Every command runs where `ansible.cfg` and the playbooks are. The repository is not world-writable here, so Ansible loads `ansible.cfg` normally |
| Install Ansible | The same two commands you ran in Lab 9 |
| Add the SSH key | Writes the secret into `~/.ssh/status-board`, where `inventory.ini` expects it, and restricts its permissions |
| Add the database password | Creates `group_vars/web/secrets.yml`, the file you made by hand in Lab 10. It exists only on the runner and disappears with it |
| Deploy | The same `ansible-playbook deploy.yml` as on your laptop, with the tag from the form passed as `-e app_version=...`. An `-e` value beats the one in `group_vars` |

The secrets and the typed version reach the shell through `env:` and are used as `"$VERSION"`. They are not pasted into the command text. That is the safe habit: text a user typed must never become part of a command line you wrote.

## 4. Push everything the workflow needs

The runner has only what is in the repository. Check what you are about to commit:

```bash
git add .github lab9-ansible-server lab10-ansible-deploy lab11-deploy-button
git status
```

`git status` should list `inventory.ini` (your server's IP), `group_vars/web/main.yml` (queue URL, database host, image name and tag), `deploy.yml` and the template. It must **not** list `group_vars/web/secrets.yml`. The IP, the queue URL and the database host are not secrets. If the secrets file appears, stop and check `lab9-ansible-server/ansible/.gitignore`.

Commit and push to the default branch. GitHub only offers a **Run workflow** button for a workflow that exists on the default branch.

## 5. Press the button

1. On GitHub open **Actions**, then **deploy** in the list on the left.
2. Click **Run workflow**, enter an image tag from Lab 5 (for example the one in `app_version`), and run it.
3. Open the run and read each step. The `Deploy` step prints the same play recap as on your laptop.

If the tag is already deployed, the recap shows `changed=0`: there is nothing to do, and the deploy is safe to repeat. Check the server from your laptop:

```bash
curl -s http://$(terraform -chdir=lab6-server/terraform output -raw public_ip)/health
```

## 6. Ship a change from push to production

This is the whole story in one go.

1. In `lab4-docker/app/app.py` change `v2` to `v3` in the two headings (or any visible text).
2. Commit and push. Wait for `app-image` to go green. Read the new tag in its summary.
3. Run the **deploy** workflow with that tag.
4. Reload the page on the server. It shows `v3`.

Nobody used a laptop to deploy. The history of who deployed which tag, and when, is in the Actions tab.

## 7. See a failed deploy

Run the workflow with a tag that does not exist, such as `doesnotexist`. The `Deploy` step fails when Ansible tries to pull the image, and the run is red.

Check the server:

```bash
curl -s http://$(terraform -chdir=lab6-server/terraform output -raw public_ip)/health
```

The previous version is still running and healthy. A failed pull stops the deploy before Ansible touches the running containers. Run the workflow again with a good tag.

## Done when

- A run of the **deploy** workflow is green, and `/health` answers on the server.
- You shipped a visible change with a push, the image build, and a click on **Run workflow**.
- You saw a run fail on a bad tag while the old version kept serving.
- You can say which two secrets the workflow uses and why it needs no AWS key.
- `git log` shows no password, key, or `secrets.yml`.

## If you finish early

**Smoke test after deploy.** Add a step at the end of the job that asks the server for `/health` from the runner. It proves that the world, and not only the server itself, can reach the app:

```yaml
      - name: Smoke test
        run: |
          IP=$(grep -o 'ansible_host=[^ ]*' inventory.ini | cut -d= -f2)
          curl -fsS "http://$IP/health"
```

**One deploy at a time.** Add `concurrency: deploy` at the top level of the workflow, next to `on:`. If someone starts a second deploy while one is running, GitHub waits for the first.

## If something fails

| What you see | What to do |
|---|---|
| There is no **Run workflow** button | `deploy.yml` is not at `.github/workflows/deploy.yml` on the default branch. Repeat step 3, then commit and push |
| `Permission denied (publickey)` | The secret `SSH_PRIVATE_KEY` is incomplete. Paste the whole file again, including both the `BEGIN` and `END` lines |
| `error in libcrypto` or `Load key ... invalid format` | The key was pasted with changed line breaks. Delete the secret and create it again from `cat ~/.ssh/status-board` |
| `Connection timed out` during the SSH step | Step 1 was skipped, or the IP in `inventory.ini` is old. Compare it with `terraform output public_ip`, commit, and push |
| `Could not match supplied host pattern` or `skipping: no hosts matched` | `inventory.ini` was not committed. Run `git status` and add it |
| `'db_password' is undefined` | The secret `DB_PASSWORD` does not exist, or its name is misspelled |
| `couldn't resolve module/action 'community.docker...'` | `requirements.yml` was not committed, or the install step failed. Open that step in the log |
| The run is green but the page shows the old version | You entered a tag that is already deployed. The page changes only when the tag changes |
