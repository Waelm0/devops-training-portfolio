# Lab 3 — CI and the take-home

About two to three hours. You will put Lab 1 and Lab 2 in a GitHub repository, make GitHub check those files on every push, extend the Ansible playbook so both containers serve a web page, and create one private S3 bucket with Terraform. Destroy the bucket the same day you create it.

GitHub Actions reads a workflow file and runs it on a clean Ubuntu machine. This workflow checks formatting and syntax. It does not apply Terraform and it does not start the Compose stack. An apply needs cloud credentials and a person reading the plan, so that step stays on your machine.

## What is in this folder

| Path | What you do with it |
|---|---|
| `.gitignore` | Copy to the repository root before the first `git add` |
| `.github/workflows/check.yml` | Copy to the repository root. GitHub only runs workflows from there |
| `terraform-aws/main.tf` | The S3 bucket. Apply and destroy it from your machine |

The workflow expects this repository layout, with the workflow at the root:

```text
.gitignore
.github/workflows/check.yml
lab1-terraform/terraform/
lab2-ansible/ansible/
lab3-ci-cd/terraform-aws/
```

## 1. Put the workflow and the gitignore at the root

From the repository root, in WSL:

```bash
cp lab3-ci-cd/.gitignore .gitignore
mkdir -p .github/workflows
cp lab3-ci-cd/.github/workflows/check.yml .github/workflows/check.yml
```

`.gitignore` keeps `.terraform/` and `*.tfstate` out of git. Commit `.terraform.lock.hcl`. The state file holds resource ids and can hold secrets. Keep AWS keys in the AWS CLI profile you already use, and out of the repository. The Ansible lab password is a local dummy and can stay in `inventory.ini`.

## 2. Read the workflow before you push it

Open `.github/workflows/check.yml`.

- `on: push` and `pull_request` start a run for every push and every pull request.
- The `terraform` job runs in `lab1-terraform/terraform`. `terraform fmt -check` fails when a `.tf` file is not in Terraform's format. `terraform init -backend=false` downloads the provider. `terraform validate` checks that the configuration is internally consistent. Neither command talks to Docker or AWS.
- The `terraform-aws` job does the same thing for `lab3-ci-cd/terraform-aws`.
- The `ansible` job installs Ansible and runs `ansible-playbook --syntax-check`. That checks the YAML and the module names. It does not connect to `web1` or `web2`.

## 3. Format, push, and get a green run

Format the Terraform you already have, and the new AWS file:

```bash
terraform -chdir=lab1-terraform/terraform fmt
terraform -chdir=lab3-ci-cd/terraform-aws fmt
```

Create the GitHub repository if you do not already have one, then from the repository root:

```bash
git add .gitignore .github lab1-terraform lab2-ansible lab3-ci-cd
git status
```

`git status` should list `.terraform.lock.hcl` and the `.tf` files. It should not list `.terraform/` or any `terraform.tfstate`. If a state file appears, stop and check that the root `.gitignore` is the file you copied in step 1.

Commit and push. On GitHub, open the Actions tab and wait until all three jobs are green.

If the format job fails, run `terraform fmt` in that directory, commit, and push again. The new run is the one that should be green.

## 4. Serve a page from both containers

Lab 2's containers have no systemd, so the `service` module cannot start Nginx. Start it with the `command` module. `creates` tells Ansible the task is already done when the pid file exists, which keeps the second run from starting Nginx again.

Add these tasks to `lab2-ansible/ansible/playbook.yml`, under `tasks:`, after the motd task:

```yaml
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Publish the web page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: |
          <h1>Hello from {{ inventory_hostname }}</h1>

    - name: Start nginx
      ansible.builtin.command: nginx
      args:
        creates: /var/run/nginx.pid
```

From `lab2-ansible`:

```bash
docker compose up -d
docker compose exec control ansible-playbook playbook.yml
docker compose exec web1 curl -s localhost
docker compose exec web2 curl -s localhost
```

Each page shows its own inventory name. Run the playbook again. The new tasks should be `ok` and the recap should show `changed=0`.

Commit and push the playbook. The Ansible job should stay green.

## 5. Create the bucket, prove it, destroy it

Use the same AWS account as the earlier AWS labs. The bucket stays private. Do not upload objects, so destroy does not have to empty the bucket first.

`name_prefix` is lowercase and unique to you. Add a few digits. The bucket name is `<prefix>-automation-lab`.

If your class uses a region other than `us-east-1`, change `region` in `lab3-ci-cd/terraform-aws/main.tf` before you plan.

The lab IAM user needs permission to create, tag, read, and delete a bucket, including versioning: `s3:CreateBucket`, `s3:DeleteBucket`, `s3:ListBucket`, `s3:GetBucketLocation`, `s3:PutBucketVersioning`, `s3:GetBucketVersioning`, `s3:PutBucketTagging`, `s3:GetBucketTagging`.

```bash
aws sts get-caller-identity
cd lab3-ci-cd/terraform-aws
terraform init
terraform plan -var="name_prefix=ada-4821"
terraform apply -var="name_prefix=ada-4821"
aws s3api get-bucket-versioning --bucket ada-4821-automation-lab
terraform destroy -var="name_prefix=ada-4821"
```

`get-bucket-versioning` should print `"Status": "Enabled"`. `destroy` should remove the bucket. An empty bucket left behind is the habit this step is here to close; destroy it before you finish.

Commit the lock file from `terraform init` (`terraform-aws/.terraform.lock.hcl`) and push. Leave the state file untracked.

## Stretch

In the playbook, set a play variable `page_title` and use it in the HTML. Notify a handler from the copy task. Start Nginx before that copy, so the reload has a running process.

```yaml
- name: Configure the web containers
  hosts: web
  become: true
  vars:
    page_title: Automation lab
  tasks:
    # ...the curl, motd, and nginx install tasks stay here...

    - name: Start nginx
      ansible.builtin.command: nginx
      args:
        creates: /var/run/nginx.pid

    - name: Publish the web page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: |
          <h1>{{ page_title }} on {{ inventory_hostname }}</h1>
      notify: Reload nginx

  handlers:
    - name: Reload nginx
      ansible.builtin.command: nginx -s reload
```

Run twice. The second run should not fire the handler, because the page did not change.

## What to hand in

Create `SUBMISSION.md` at the repository root and push it. Include:

- The link to the green Actions run.
- The Ansible recap line from the second Nginx run (`changed=0`).
- The `terraform destroy` summary for the bucket.
- One sentence on what the plan wanted to change when you moved Nginx from host port 8080 to 8081 in Lab 1.

## If something fails

| What you see | What to do |
|---|---|
| Actions never starts | The workflow is not at `.github/workflows/check.yml` on the default branch. Repeat the copy in step 1 and push |
| `terraform fmt -check` fails | Run `terraform fmt` in the directory named by that job, commit, and push |
| The Ansible job fails the syntax check | The playbook YAML is invalid, often because a task is indented at the play level. Compare it with the Lab 2 readme, then push the fix |
| S3 rejects the bucket name | Use a lowercase prefix and add digits until the name is unique |
| `terraform destroy` waits on a non-empty bucket | Empty the bucket in the console, then destroy again |
| A state file shows up in `git status` | Copy `lab3-ci-cd/.gitignore` to the repository root. If the file was already committed, ask the instructor before rewriting history |
