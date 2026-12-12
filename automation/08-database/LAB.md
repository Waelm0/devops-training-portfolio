# Lab 8 — A private database on RDS

About 60 minutes, of which about 10 are spent waiting for AWS. You will create a PostgreSQL database with Amazon RDS, make it reachable **only from your server**, and prove both halves.

Work in `lab6-server/terraform` again. This lab adds a file and two small edits. This folder (`lab8-database`) only holds this readme.

**RDS** is a database that AWS runs for you: it installs Postgres, stores the data on disks it manages, and keeps the machine healthy. You get an address and a port, and you connect like to any Postgres. The container database from Lab 4 was fine for a laptop; a real app uses a managed database.

## Who may talk to the database

In Lab 7 the question was "what may the server do in AWS?" This lab asks a different one: "which machines may open a network connection to the database?" Two things control that:

| Setting | What it does here |
|---|---|
| `publicly_accessible = false` | The database gets no public address. Nobody on the internet can reach it |
| The database's **security group** | Allows port 5432 **only from the server's security group**, not from an IP range |

Allowing "the web server's security group" is better than allowing an IP address. If the server is replaced and gets a new address, the rule still matches, because the rule names the group and not the number.

## 1. Choose a password

The database needs a master password. A password must never go into a `.tf` file or a committed file. Set it as an environment variable for this terminal session. Terraform reads any variable named `TF_VAR_<name>`:

```bash
read -s -p "Database password: " TF_VAR_db_password; export TF_VAR_db_password; echo
```

Use at least 12 characters, with letters and digits. Do not use `/`, `@`, `"`, `'` or spaces; RDS refuses them. Also avoid `\`, `$`, `#` and `:`, which cause trouble in shells and YAML files in later labs. Write the password down somewhere safe. You need it again in Lab 10, and the environment variable disappears when you close the terminal.

## 2. Add the variable

Add this to `lab6-server/terraform/variables.tf`:

```hcl
variable "db_password" {
  type        = string
  sensitive   = true
  description = "Password for the database user. Set it with the TF_VAR_db_password environment variable."
}
```

`sensitive = true` makes Terraform print `(sensitive value)` instead of the password in plans and logs.

## 3. Write the database

Create `database.tf` in the same folder:

```hcl
# RDS wants subnets in at least two availability zones.
# The default network has one subnet per zone.
data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

resource "aws_db_subnet_group" "board" {
  name       = "${var.name_prefix}-board-db"
  subnet_ids = data.aws_subnets.default.ids
}

# The database's own firewall: port 5432, only from the web server's group.
resource "aws_security_group" "db" {
  name        = "${var.name_prefix}-board-db"
  description = "Postgres from the app server only"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description     = "Postgres from the web server"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.web.id]
  }
}

resource "aws_db_instance" "board" {
  identifier        = "${var.name_prefix}-board"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  allocated_storage = 20

  db_name  = "board"
  username = "board"
  password = var.db_password

  db_subnet_group_name   = aws_db_subnet_group.board.name
  vpc_security_group_ids = [aws_security_group.db.id]
  publicly_accessible    = false

  # Lab settings: no automated backups and no final snapshot,
  # so that destroy leaves nothing behind.
  backup_retention_period = 0
  skip_final_snapshot     = true
}
```

Read it once:

| Part | Meaning |
|---|---|
| `data "aws_subnets"` and the subnet group | Tell RDS which parts of the network it may use |
| `aws_security_group.db` | The firewall rule described above. `security_groups = [...]` is the "only from the web server" part |
| `engine = "postgres"` | AWS picks its current default Postgres version. The app works with any recent one |
| `db_name`, `username`, `password` | The database, the user, and the password from step 1 |
| `skip_final_snapshot = true` | When you destroy the database, AWS does not keep a last copy. Without it, `destroy` fails or leaves a snapshot behind that costs money |

Add these to `outputs.tf`:

```hcl
output "db_host" {
  value = aws_db_instance.board.address
}

output "db_name" {
  value = aws_db_instance.board.db_name
}
```

## 4. Plan and apply

```bash
terraform plan
```

You should see `Plan: 3 to add, 0 to change, 0 to destroy.`: the subnet group, the security group and the database. Find `password` in the plan. It says `(sensitive value)`.

```bash
terraform apply
```

Type `yes`. Creating a database takes **5 to 15 minutes**, and `Still creating...` lines are normal. While it runs, in a second terminal, check the status from time to time:

```bash
aws rds describe-db-instances --region eu-central-1 --db-instance-identifier PREFIX-board \
  --query "DBInstances[0].[DBInstanceStatus,PubliclyAccessible]" --output text
```

Replace `PREFIX` with your `name_prefix`. `creating` becomes `available`. It also prints `False` for `PubliclyAccessible`.

## 5. Prove the internet cannot reach it

```bash
DB_HOST=$(terraform output -raw db_host)
echo "$DB_HOST"
timeout 6 bash -c "</dev/tcp/$DB_HOST/5432" && echo "port is open" || echo "blocked or unreachable"
```

You should see `blocked or unreachable`. The name resolves, but it points to a private address, and the database does not accept traffic from your laptop.

## 6. Prove the server can reach it

```bash
$(terraform output -raw ssh_command)
```

On the server:

```bash
sudo apt-get update
sudo apt-get install -y postgresql-client
read -s -p "Database password: " PGPASSWORD; export PGPASSWORD; echo
psql -h DB_HOST_FROM_ABOVE -U board -d board -c "select now();"
```

Replace `DB_HOST_FROM_ABOVE` with the value printed in step 5. You should see the current time. The server may talk to the database and your laptop may not, and you did not need an IP address anywhere.

Stay on the server for the next step.

## 7. Break the rule and watch it break

On your laptop, in `database.tf`, change `from_port` and `to_port` in the `ingress` block of `aws_security_group.db` from `5432` to `5433`. Run `terraform plan`. The plan shows `~` on the security group (an in-place change). Apply it.

Back on the server:

```bash
PGCONNECT_TIMEOUT=5 psql -h DB_HOST_FROM_ABOVE -U board -d board -c "select now();"
```

It fails with `timeout expired`. Nothing is wrong with the database or the password. The firewall no longer lets port 5432 through. A **timeout** points to a firewall, just like in Lab 6.

Change both ports back to `5432`, apply again, and run the `psql` command once more. It works. Leave the server with `exit`.

## 8. Where the password really is

`sensitive` only hides the password on the screen. Ask how many times the state file contains a `password` entry:

```bash
grep -c '"password"' terraform.tfstate
```

It is stored in `terraform.tfstate`, in plain text. That is why this file must **never** be committed, and why the `.gitignore` from Lab 3 lists `*.tfstate`. Treat the state file like a password file. (Real teams keep state in a protected remote location. That is beyond this series.)

## 9. Stop or continue

The database is the most expensive resource in this series. If you stop for the day, run `terraform destroy` in `lab6-server/terraform`. Expect the database to take a few minutes to delete. The next time, the whole stack comes back with `terraform apply`, with an empty database.

If you continue to Lab 9 now, keep it running.

## Done when

- `terraform output` shows `db_host` and `db_name`.
- From your laptop, the connection test says `blocked or unreachable`. From the server, `psql` returns the time.
- With the rule changed to port 5433, `psql` from the server times out. With port 5432 back, it works.
- You can say why the rule names a security group and not an IP address.
- You can say where the password is stored and why that file is not committed.

## If you finish early

Change `instance_class` to `db.t3.small` and run `terraform plan` only. The plan shows `~`. Search the plan output for `apply_immediately`. Without it, AWS may wait for the next maintenance window instead of changing the database now. Undo your edit. This is a real surprise: a plan can say "change" while AWS decides when.

## If something fails

| What you see | What to do |
|---|---|
| `No value for required variable` for `db_password` | Run the `read -s` line from step 1 again in this terminal, then run Terraform |
| `InvalidParameterValue` about `MasterUserPassword` | The password is too short or contains `/`, `@`, `"`, `'` or a space. Choose another and set it again |
| `DBSubnetGroupDoesNotCoverEnoughAZs` | The default network has fewer than two subnets in different zones. Tell your instructor |
| `DBInstanceAlreadyExists` or `DBSubnetGroupAlreadyExists` | The names are taken, often by an earlier try of yours. Remove the leftover or change `name_prefix` |
| `FreeTierRestrictionError` or an error about the instance class or backups | Your account type has limits. Send the full message to your instructor |
| `UnauthorizedOperation` or `not authorized to perform: rds:...` | Your AWS user lacks a permission. Send the full message to your instructor |
| `psql` says `could not translate host name` | You mistyped the host. Copy it again from `terraform output -raw db_host` |
| `psql` says `password authentication failed` | You typed a different password than the one in `TF_VAR_db_password` |
| `psql` waits and times out from the server | The `ingress` rule has the wrong port or points to the wrong group. Run `terraform plan`. It should say no changes |
