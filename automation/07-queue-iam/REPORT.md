# Lab 7 — SQS queue and an IAM role for the server

[Lab guide](LAB.md)

**Date:** 12 December 2026 · **Environment:** Terraform, AWS CLI, SSH, AWS `eu-central-1`

## Objective

Add an SQS queue for Status Board messages and give the EC2 server its own IAM role, so the application can use the queue without any stored AWS keys. Prove which calls the role allows and which it denies.

## Architecture

The web container sends messages to SQS; the worker receives them and stores them in the database (Lab 8). The server gets temporary credentials from its instance profile. An IAM role has four parts, and I configured each one in `iam.tf`:

| Part | What it does here |
|---|---|
| Trust policy | Allows the EC2 service to assume the role |
| Permissions policy | Allows `SendMessage`, `ReceiveMessage`, `DeleteMessage`, and `GetQueueAttributes` on the board queue only |
| Permissions boundary | Caps the role at those four queue actions, whatever policy is attached later |
| Instance profile | Attaches the role to the EC2 instance |

## Implementation

- `queue.tf` creates the `board-messages` queue with a 30-second visibility timeout and one-day retention.
- `iam.tf` creates the role, its inline queue policy, and the instance profile.
- The account owner installed two small bootstrap policies: a scoped provisioning policy for my `devops` user and the role boundary.

```bash
terraform apply
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "hello from my laptop"
aws sqs receive-message --queue-url "$QUEUE_URL"
ssh ubuntu@<elastic-ip>
aws sts get-caller-identity          # on the server
aws s3 ls                            # must be denied
aws sqs purge-queue --queue-url "$QUEUE_URL"   # must be denied
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Queue created | The apply created the queue. The same apply replaced the EC2 instance because the Ubuntu AMI lookup had moved to a newer image, and the Elastic IP was reassociated. | `01-user-queue-apply-and-ec2-replacement.png` |
| Queue from the laptop | Send and receive returned the same message ID and body. | `02-user-laptop-send-and-receive.png` |
| Server before the role | After verifying the new host key fingerprint against the EC2 console log, I connected. The AWS CLI on the server returned `Unable to locate credentials`, as expected. | `03-user-ssh-and-no-credentials.png` |
| Role apply | Applied with `3 added, 1 changed, 0 destroyed`: role, policy, and instance profile created; the profile attached to the existing instance in place. | `06-user-iam-apply-and-ssh-timeout.png` |
| Server identity | `aws sts get-caller-identity` on the server returned an assumed-role ARN for the board app role. | `07-user-ssh-restored-and-assumed-role.png` |
| Allowed and denied calls | The server sent and received a test message. `aws s3 ls` and `purge-queue` both returned `AccessDenied`. | `08-user-server-sqs-and-s3-denial.png`, `11-user-purge-denied.png` |
| Removing a permission | With `sqs:SendMessage` removed from the policy, sending was denied while receiving still worked. | `09-user-send-denied-receive-allowed.png` |
| Restoring it | After putting `SendMessage` back, a new send succeeded. | `10-user-send-permission-restored.png` |

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| The IAM apply failed with HTTP 403 `AccessDenied` on `iam:CreateRole`, twice. | My `devops` user had no policy allowing role creation. The account owner added the scoped provisioning policy and the permissions boundary, and Terraform now requests the boundary when it creates the role. (`04-user-iam-create-role-denied.md`) |
| A later plan wanted to replace the EC2 instance. | The `most_recent` Ubuntu AMI lookup had picked up a newer image. I pinned the AMI to the image the instance was already running, and the plan changed to an in-place profile attachment. (`05-user-iam-plan-with-ec2-replacement.png`) |
| SSH timed out after the apply. | My public IP had changed. I updated the SSH rule to my current `/32` address and reconnected. |
| `NonExistentQueue` in a new SSH session. | The shell variables for the region and queue URL were not set in that session. Setting them again fixed the call. |

## Security considerations

- The server has no stored keys; it uses short-lived role credentials from the instance profile.
- The role can touch one queue and four actions only, and the boundary prevents that from ever growing.
- Removing `SendMessage` showed that the boundary grants nothing by itself; only the policy grants access.
- The bootstrap policies are temporary and were deleted in Lab 12.

## Lessons learned

- Trust policy = who can assume the role; permissions policy = what the role can do; boundary = the maximum it could ever do; instance profile = how EC2 receives it.
- Testing the denied calls is as important as testing the allowed ones.
- An unpinned AMI lookup can replace a server unexpectedly; read the plan for `-/+`.

## Cleanup

The queue, role, policy, and instance profile were kept for Labs 8–11 and destroyed in Lab 12, together with the two bootstrap policies.

## Conclusion

The application on EC2 now reaches SQS through a least-privilege role, and both the allowed and denied paths were proven from the server.
