# Lab 12 — Clean up everything

[Lab guide](LAB.md)

**Date:** 12 December 2026 · **Environment:** Terraform, AWS CLI, GitHub, Docker on macOS

## Objective

Remove every resource the training created, in AWS, on GitHub, and on my machine, and prove with a read-only check that nothing was left behind.

## Implementation

1. **AWS.** Ran a saved destroy plan from the shared Terraform folder, then confirmed the state was empty.
2. **IAM bootstrap.** The account owner removed the two temporary Lab 7 policies (the role boundary and the scoped `devops` policy).
3. **GitHub.** Deleted the `SSH_PRIVATE_KEY` and `DB_PASSWORD` secrets and the public `status-board` package.
4. **Local machine.** Removed the stopped `tf-web` container, the Status Board images, the lab SSH key pair, the Ansible secrets file, and the old Terraform state backup.
5. **Verification.** Ran `check-leftovers.sh`, a read-only script that lists anything still matching the lab prefix or tags.

```bash
export TF_VAR_db_password="any-value"
terraform plan -destroy -out destroy.plan
terraform apply destroy.plan
terraform state list
./check-leftovers.sh
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Destroy plan | All 11 stack resources marked for destruction. | `01-terraform-destroy-plan.txt` |
| Destroy | `Apply complete! Resources: 0 added, 0 changed, 11 destroyed.` The database was deleted without a final snapshot, and `terraform state list` returned nothing. | `02-terraform-destroy.txt` |
| Local cleanup | Containers, images, key pair, secrets file, and old state backup removed. | `03-local-cleanup.txt` |
| Leftover check | Every line `ok` and `Nothing left behind.` | `04-check-leftovers.txt` |
| IAM bootstrap policies | Both temporary policies confirmed deleted. | `05-bootstrap-policies.txt` |
| GitHub | No Actions secrets and an empty package list. | — |

The leftover check covered:

```text
ok     EC2 servers (not terminated)
ok     EBS volumes
ok     Elastic IP addresses
ok     EC2 key pair
ok     Security groups
ok     SQS queues
ok     IAM roles
ok     IAM instance profiles
ok     RDS databases
ok     RDS subnet groups
ok     RDS snapshots
ok     RDS automated backups
ok     Other resources tagged Project=status-board
ok     Lab 3 S3 bucket
ok     Containers from Labs 1, 2 and 4
ok     Volumes from Lab 4
ok     Images named status-board

Nothing left behind.
```

## Errors and troubleshooting

No errors. Terraform needs the `db_password` variable to be set even for a destroy, so I exported a placeholder value as the guide describes.

## Security considerations

- Deleting the GitHub secrets and the lab SSH key removes every credential the pipeline used.
- The verification script only reads; it never deletes, so running it cannot cause damage.
- Removing the bootstrap IAM policies returns the `devops` user to its original permissions.

## Lessons learned

- Cleanup is part of the work, not an afterthought, and it needs proof just like a deployment.
- `terraform destroy` removes only what is in state; resources created by hand or by other labs need their own check.

## Cleanup status

Complete. A Cost Explorer review is scheduled for 13 December, once AWS billing data has refreshed.

## Conclusion

The training ended with nothing running and nothing billable left in AWS, GitHub, or on my machine.
