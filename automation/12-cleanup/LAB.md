# Lab 12 — Clean up: leave nothing behind

About 30 minutes, plus a few minutes of waiting for AWS. You will destroy everything Labs 4 to 11 created, prove with a script that nothing is left, and clean your own machine and GitHub.

Resources that nobody uses still cost money. A forgotten database or a public IP address that sits unattached is billed every hour. Cleaning up is part of the work, and you now have the tools to do it in a way that you can check.

The order matters. You destroy things first, then you **check**, then you clean the places that Terraform does not know about.

## What is in this folder

| Path | What you do with it |
|---|---|
| `check-leftovers.sh` | Run it. It only **reads** from AWS and Docker, lists anything left, and never deletes |

## Before you start

- Run these commands in WSL, from the repository root.
- You need the same AWS profile and the same `name_prefix` you used in Lab 6.
- Do **not** delete `terraform.tfstate` or the `.terraform` folder before the destroy has finished. The state file is how Terraform knows what to remove.

## 1. Destroy the AWS stack

One `destroy` removes everything from Labs 6, 7 and 8: the server, the fixed IP, the firewalls, the key pair, the queue, the role with its policy and profile, and the database.

```bash
cd lab6-server/terraform
export TF_VAR_db_password="any-value"
terraform destroy
```

Terraform asks for the database password because the variable has no default. Destroying does not use it, so any value is fine.

Read the plan. Every line starts with `-`. It should say `Plan: 0 to add, 0 to change, 11 to destroy.` (12 if you added the dead-letter queue). Type `yes`. The database takes the longest, usually a few minutes. The last line is `Destroy complete! Resources: 11 destroyed.`

Then forget the password in this terminal:

```bash
unset TF_VAR_db_password
cd ../..
```

## 2. Destroy the earlier labs too

If you still have anything from the first three labs, remove it now. Skip the ones you already removed.

| Lab | Command |
|---|---|
| Lab 1 | `cd lab1-terraform/terraform && terraform destroy` |
| Lab 2 | `cd lab2-ansible && docker compose down` |
| Lab 3 | `cd lab3-ci-cd/terraform-aws && terraform destroy -var="name_prefix=YOUR-LAB3-PREFIX"` |
| Lab 4 | `cd lab4-docker && docker compose down -v` |

## 3. Check that nothing is left

```bash
bash lab12-cleanup/check-leftovers.sh YOUR_NAME_PREFIX
```

If you used a different prefix for the Lab 3 bucket, add it as a second argument: `bash lab12-cleanup/check-leftovers.sh YOUR_NAME_PREFIX YOUR_LAB3_PREFIX`.

The script looks for servers, Elastic IPs, key pairs, security groups, queues, IAM roles and profiles, RDS databases, subnet groups, snapshots and automated backups, anything carrying your `Project` and `Owner` tags, the Lab 3 bucket, and local Docker containers, volumes and images. Every line says `ok` or `FOUND`. You want this at the end:

```text
Nothing left behind.
```

That final line appears only when every AWS and Docker check succeeds and returns no matches. If you see `error` or `skip`, resolve the failed check or verify it separately before recording a clean result.

Two things can fool you:

- The tag index can briefly list recently deleted resources. The script checks instances and EBS volumes against EC2's inventory and uses the tag index for the remaining resource types.
- The script only knows names that start with your prefix and the tags Terraform added. A resource that you created by hand in the console under another name is not found. Look through the console once, in **eu-central-1**, in EC2, RDS, SQS and IAM.

## 4. If something was FOUND

First, run `terraform destroy` again in the folder that created it, and read the error. Most failures say what still depends on the resource. The usual one is a security group that cannot be deleted while a server or database still uses it. Wait a minute and run `destroy` again.

If Terraform cannot help (for example, you lost the state file), delete by hand. **Only delete resources that carry your own prefix.** Do them in this order, because later steps depend on earlier ones:

1. Database. Use `--skip-final-snapshot` and remove its automated backups:

   ```bash
   aws rds delete-db-instance --region eu-central-1 --db-instance-identifier PREFIX-board \
     --skip-final-snapshot --delete-automated-backups
   aws rds wait db-instance-deleted --region eu-central-1 --db-instance-identifier PREFIX-board
   aws rds delete-db-subnet-group --region eu-central-1 --db-subnet-group-name PREFIX-board-db
   ```

   For a leftover snapshot: `aws rds delete-db-snapshot --region eu-central-1 --db-snapshot-identifier THE-SNAPSHOT`.

2. Server, then the fixed IP:

   ```bash
   aws ec2 terminate-instances --region eu-central-1 --instance-ids INSTANCE_ID
   aws ec2 wait instance-terminated --region eu-central-1 --instance-ids INSTANCE_ID
   aws ec2 describe-addresses --region eu-central-1 --filters "Name=tag:Owner,Values=PREFIX" \
     --query "Addresses[].AllocationId" --output text
   aws ec2 release-address --region eu-central-1 --allocation-id eipalloc-XXXX
   ```

3. Security groups, the database one first (it refers to the server's group), then the key pair:

   ```bash
   aws ec2 delete-security-group --region eu-central-1 --group-id DB_SECURITY_GROUP_ID
   aws ec2 delete-security-group --region eu-central-1 --group-id WEB_SECURITY_GROUP_ID
   aws ec2 delete-key-pair --region eu-central-1 --key-name PREFIX-board
   ```

4. Queue:

   ```bash
   aws sqs delete-queue --region eu-central-1 --queue-url QUEUE_URL
   ```

5. IAM, in this order (a role cannot be deleted while it still has a policy or is in a profile):

   ```bash
   aws iam delete-role-policy --role-name PREFIX-board-app --policy-name queue-access
   aws iam remove-role-from-instance-profile --instance-profile-name PREFIX-board-app --role-name PREFIX-board-app
   aws iam delete-instance-profile --instance-profile-name PREFIX-board-app
   aws iam delete-role --role-name PREFIX-board-app
   ```

6. The Lab 3 bucket, if it is still there and empty: `aws s3 rb s3://YOUR-LAB3-PREFIX-automation-lab`.

Run the script again after each fix until it says `Nothing left behind.`

## 5. Clean up GitHub

Terraform and Ansible are done, but GitHub still holds things from these labs:

| What | How |
|---|---|
| Secrets `SSH_PRIVATE_KEY` and `DB_PASSWORD` | Repository **Settings → Secrets and variables → Actions**, delete both. The key they hold no longer opens any server |
| The `status-board` container image | Your profile or repository, **Packages → status-board → Package settings → Delete this package**. Images do not cost money for a small public package, but they stay public until you remove them |
| The `deploy` workflow | It does no harm without the secrets. Delete `.github/workflows/deploy.yml` if you do not want a button that fails |

## 6. Clean up your machine

```bash
rm -f ~/.ssh/status-board ~/.ssh/status-board.pub
rm -f lab9-ansible-server/ansible/group_vars/web/secrets.yml
```

The first line removes the key pair (the AWS half is already gone). The second removes the file holding your database password.

Docker: the checks above already listed containers, volumes and images from these labs. Remove the ones that belong to you with `docker rm`, `docker volume rm` and `docker image rm`, naming each one. Do not run `docker system prune -a` unless you know what else is on this machine.

Optional, to free disk space: delete the Ansible environment with `rm -rf ~/ansible-venv`, and the `.terraform` folders and `terraform.tfstate*` files in `lab6-server/terraform` (only now that the stack is destroyed).

## 7. Check the bill

The next day, open **Billing and Cost Management → Cost Explorer** in the AWS console, group by service, and look at the last two days. EC2 (including the public IPv4 address) and RDS should stop growing after your destroy. If they keep growing, something is still running somewhere; look at the other regions too.

## What to hand in

Add a section to `SUBMISSION.md` (the file from Lab 3) with:

- The link to a green run of the **deploy** workflow (Lab 11).
- The last line of `terraform destroy` for the stack (`Destroy complete! Resources: 11 destroyed.`).
- The full output of `check-leftovers.sh`, ending in `Nothing left behind.`
- Two sentences: what the **trust policy** of your role says, and what the **permissions policy** says.

## Done when

- `terraform destroy` for `lab6-server/terraform` finished with `Destroy complete!`.
- `check-leftovers.sh` ends with `Nothing left behind.`
- The two GitHub secrets are deleted, and `~/.ssh/status-board` and `secrets.yml` are gone from your machine.

## If something fails

| What you see | What to do |
|---|---|
| `terraform destroy` asks `var.db_password` | Run `export TF_VAR_db_password="any-value"` first |
| `DependencyViolation` on a security group | The server or the database that uses it is still being deleted. Wait a minute and run `terraform destroy` again |
| `terraform destroy` says there is nothing to destroy, but the script says `FOUND` | The state file is gone or you are in the wrong folder. Use the manual commands in step 4 |
| `InvalidIPAddress.InUse` when releasing the IP | The server still exists. Terminate it and wait for it to finish, then release the address |
| The script shows `AccessDenied` for an IAM or RDS call | Your AWS user may not list that service. Check that service in the console instead, or ask your instructor |
| The tag search still shows a terminated server | It can take a while to disappear. Check that the EC2 line says `ok`, and run the script again later |
| `Docker is not running, so these checks were skipped` | Start Docker and run the script again |
