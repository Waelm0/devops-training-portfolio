# Lab 7 — A queue, and a role that is allowed to use it

About 75 minutes. You will create an SQS queue, then give the server **permission** to use that queue and nothing else. You will prove both the "allowed" and the "denied" side from the server itself.

Work in `lab6-server/terraform`. This lab adds files to that folder. This folder (`lab7-queue-iam`) only holds this readme.

## Why a queue

Until now the web app saved each message straight into the database. With a **queue** in between, the web container drops the message on the queue and answers at once. A second container, the **worker**, takes messages off the queue and saves them. If the database is slow or down for a minute, messages wait in the queue instead of being lost.

```text
curl POST  ->  web container  ->  SQS queue  ->  worker container  ->  database
```

SQS is AWS's managed queue. You create it and AWS runs it. Two words to know:

- A message you **receive** is not gone. It becomes invisible for the **visibility timeout** (here 30 seconds). If the worker **deletes** it in time, it is finished. If the worker crashes first, the message becomes visible again and another try happens. This is why `worker.py` saves to the database first and deletes the message second.
- A message stays in the queue for at most the **retention** time you set (here one day).

## Why a role

The app on the server must send and receive messages, and AWS will not answer a caller it cannot identify. The obvious fix is to put an access key into the server. Do not. A key on a server can be copied, leaked in a screenshot, or forgotten for years.

Instead the server gets an **IAM role**. A role has no password and no keys. The server asks AWS for credentials, and AWS hands back temporary ones that expire in hours and renew by themselves. Nothing secret is stored anywhere.

There are three different identities in this series, and each has its own permissions:

| Who | Needs to | Gets its permissions from |
|---|---|---|
| **You** (an IAM user) | Create servers, queues, databases and roles with Terraform | The policy attached to your user. Your instructor set it up |
| **The server** (an EC2 instance) | Send, receive and delete messages on one queue | The **role** you create in this lab |
| **GitHub Actions** | Log in to the server over SSH and run Ansible | An SSH key. It needs no AWS identity at all |

## The four pieces of a role

| Piece | The question it answers | In Terraform |
|---|---|---|
| **Trust policy** | *Who is allowed to use this role?* | `assume_role_policy` on the role |
| **Permissions policy** | *What may the role do?* | `aws_iam_role_policy` |
| **Resource** | *On which things?* A specific queue, not every queue | The `resources` line in the policy |
| **Instance profile** | *How does a server get the role?* An EC2 server cannot hold a role directly. It holds a profile that contains the role | `aws_iam_instance_profile` |

AWS denies everything by default. A request works only if a policy **allows** it. You will write the smallest list of allows that lets the app work. That habit is called **least privilege**.

## 1. Create the queue

Create `queue.tf` in `lab6-server/terraform`:

```hcl
resource "aws_sqs_queue" "messages" {
  name                       = "${var.name_prefix}-board-messages"
  visibility_timeout_seconds = 30
  message_retention_seconds  = 86400
}
```

Add these to `outputs.tf`:

```hcl
output "queue_url" {
  value = aws_sqs_queue.messages.url
}

output "queue_arn" {
  value = aws_sqs_queue.messages.arn
}
```

An **ARN** (Amazon Resource Name) is the unique name of one AWS thing. It is what policies point at. The **URL** is what programs use to talk to the queue.

```bash
cd lab6-server/terraform
terraform plan
terraform apply
```

The plan shows `Plan: 1 to add`.

## 2. Use the queue as yourself

Your own IAM user may use SQS, so this works from your laptop:

```bash
QUEUE_URL=$(terraform output -raw queue_url)
aws sqs send-message --region eu-central-1 --queue-url "$QUEUE_URL" --message-body "hello from my laptop"
aws sqs receive-message --region eu-central-1 --queue-url "$QUEUE_URL"
```

`receive-message` prints the message. If it prints nothing, run it again: SQS can answer an early request with an empty list. Do not delete the message yet.

## 3. Try from the server, before it has a role

```bash
$(terraform output -raw ssh_command)
```

On the server, install the AWS command-line tool and try to use it:

```bash
sudo snap install aws-cli --classic
export AWS_DEFAULT_REGION=eu-central-1
aws sts get-caller-identity
```

You get `Unable to locate credentials`. The server has no identity. (Installing by hand is fine for a quick test. In Lab 9 Ansible installs what the server needs.)

Stay logged in to the server, or log in again after step 5.

## 4. Write the role

Create `iam.tf` in the same folder. Read the comments; every block answers one of the questions above.

```hcl
# Trust policy: who may use the role? Only the EC2 service.
data "aws_iam_policy_document" "ec2_trust" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

# The role itself, with that trust policy.
resource "aws_iam_role" "app" {
  name               = "${var.name_prefix}-board-app"
  assume_role_policy = data.aws_iam_policy_document.ec2_trust.json
}

# Permissions policy: what may the role do, and on which resource?
data "aws_iam_policy_document" "queue_access" {
  statement {
    sid = "UseTheBoardQueue"

    actions = [
      "sqs:SendMessage",
      "sqs:ReceiveMessage",
      "sqs:DeleteMessage",
      "sqs:GetQueueAttributes",
    ]

    resources = [aws_sqs_queue.messages.arn]
  }
}

# Attach the permissions policy to the role.
resource "aws_iam_role_policy" "queue_access" {
  name   = "queue-access"
  role   = aws_iam_role.app.id
  policy = data.aws_iam_policy_document.queue_access.json
}

# The instance profile is the wrapper that lets a server hold the role.
resource "aws_iam_instance_profile" "app" {
  name = "${var.name_prefix}-board-app"
  role = aws_iam_role.app.name
}
```

Terraform builds the policies as JSON. This is the permissions policy as AWS stores it. This is how you will see policies in the console and in documentation:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseTheBoardQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:eu-central-1:123456789012:ada-4821-board-messages"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `Effect: Allow` | This statement grants something. (`Deny` exists too, and always wins over an `Allow`) |
| `Action` | The API calls that are granted. The app needs to send, receive and delete. `GetQueueAttributes` lets you check how many messages are waiting |
| `Resource` | **Which** queue. The ARN of this one queue, not `*`. A role that may use `*` could read every queue in the account |

And the trust policy as AWS stores it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

`Principal` is **who**. Here only the EC2 service may pick up the role (`sts:AssumeRole`), which is what an EC2 server does when it starts using its profile.

Last, attach the profile to the server. In `server.tf`, add one line inside `resource "aws_instance" "web"`, below `key_name`:

```text
  iam_instance_profile = aws_iam_instance_profile.app.name
```

## 5. Plan, apply, and read the plan

```bash
terraform fmt
terraform plan
```

You should see `Plan: 3 to add, 1 to change, 0 to destroy.` Match them:

- `+` the role, the policy, and the instance profile.
- `~` the server. It gets its profile **in place**; it is not replaced and does not restart.

```bash
terraform apply
```

If the apply fails with `Invalid IAM Instance Profile name`, AWS has not yet finished creating the profile. Run `terraform apply` again.

## 6. Prove it from the server

On the server (log in again if needed, and set the region):

```bash
export AWS_DEFAULT_REGION=eu-central-1
aws sts get-caller-identity
```

The `Arn` now ends in `assumed-role/PREFIX-board-app/i-...`. The server **is** the role. No key was copied anywhere.

Use the queue (paste your queue URL, from `terraform output -raw queue_url` on your laptop):

```bash
QUEUE_URL=https://sqs.eu-central-1.amazonaws.com/ACCOUNT/PREFIX-board-messages
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "hello from the server"
aws sqs receive-message --queue-url "$QUEUE_URL"
```

Both work. Now try things the policy does not allow:

```bash
aws sqs purge-queue --queue-url "$QUEUE_URL"
aws s3 ls
```

Both fail with `AccessDenied` (or `AccessDeniedException`). The first is the right queue but a wrong action. The second is a different service. That is least privilege at work: even if someone breaks into this server, they can only touch this one queue, and only in these four ways.

Credentials also keep working without a login. The AWS tools get them from a local address that only the server can reach. Look, but do not copy anything you see:

```bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

That prints the **name** of the role. The credentials behind it are temporary and are never stored on disk. The `boto3` library in the app asks the same address, so the app needs no key in its settings.

## 7. Take a permission away

On your laptop, in `iam.tf`, delete the line `"sqs:SendMessage",` from the actions. Plan and apply. The plan shows a single `~` on `aws_iam_role_policy.queue_access`.

Wait about ten seconds (IAM changes take a moment to spread), then on the server:

```bash
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "this should fail"
aws sqs receive-message --queue-url "$QUEUE_URL"
```

Sending fails with `AccessDenied`. Receiving gives no error (it may print nothing if the queue is empty or its messages are still invisible). Put the line back, apply again, and confirm that sending works. Leave the server with `exit`.

## 8. Why the hop limit in Lab 6

Open `server.tf` and read the `metadata_options` block again. The metadata address you used in step 6 only answers a request that reaches it in a limited number of network hops. A program on the server itself is one hop away. A program **inside a Docker container** is one hop further. With the default limit of 1 the container's request never gets an answer, and `boto3` reports `Unable to locate credentials`, even though the role is attached. You set the limit to `2` in Lab 6, which is why the containers will work in Lab 10.

## Done when

- `terraform apply` created the queue, the role, the policy and the profile.
- `aws sts get-caller-identity` on the server shows an `assumed-role` ARN, and `send-message` works from there.
- `purge-queue` and `aws s3 ls` are denied on the server.
- After you removed `sqs:SendMessage`, sending failed. After you added it back, it worked.
- You can explain the difference between the trust policy and the permissions policy in one sentence each.

## If you finish early

Add a **dead-letter queue**, the place where a message goes after it has failed three times. Add this to `queue.tf` and add the `redrive_policy` line to the existing queue:

```hcl
resource "aws_sqs_queue" "dead" {
  name = "${var.name_prefix}-board-dead"
}
```

```text
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dead.arn
    maxReceiveCount     = 3
  })
```

Plan it. The first queue shows `~`, the second `+`. Does the role need permission on the dead-letter queue? Think first, then test from the server: SQS itself moves the message, so the role does not.

## If something fails

| What you see | What to do |
|---|---|
| `QueueDeletedRecently` | You deleted a queue with that name less than a minute ago. Wait 60 seconds and apply again |
| `AccessDenied` for `iam:CreateRole` or `iam:PassRole` when you apply | Your own IAM user may not manage roles. Send the full message to your instructor |
| `Invalid IAM Instance Profile name` | Run `terraform apply` again after a few seconds |
| `snap: command not found` or the install fails | The server has no route to the internet. Check that the egress rule from Lab 6 exists (`terraform plan` should say no changes) |
| `aws sts get-caller-identity` still says `Unable to locate credentials` after apply | Wait a minute and try again. Confirm the line `iam_instance_profile = ...` is inside the server resource and that the plan showed `~` for the server |
| `AccessDenied` on `send-message` in step 6 | The queue URL belongs to a different queue, or `sqs:SendMessage` is missing from the actions list |
