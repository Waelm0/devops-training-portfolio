# Lab 8 — Private PostgreSQL on RDS

[Lab guide](LAB.md)

**Date:** 12 December 2026 · **Environment:** Terraform, AWS RDS, EC2, PostgreSQL client, AWS `eu-central-1`

## Objective

Create a PostgreSQL database that only the web server can reach, prove that it is not reachable from the internet, and understand why the Terraform state file must be treated as a secret.

## Architecture

EC2 web server (web security group) → TCP 5432 → RDS PostgreSQL `db.t3.micro`, database `board`, in a DB subnet group. The database security group allows port 5432 **only from the web server's security group**, not from an IP range, so the rule keeps working when the server's IP changes. `publicly_accessible` is `false`.

## Implementation

- Added `database.tf` to the shared Lab 6 Terraform folder: the DB subnet group, the database security group, and the RDS instance.
- Declared the database password as a `sensitive` variable supplied through `TF_VAR_db_password`, never written in a file.
- Added `db_host` and `db_name` outputs for the Ansible labs.

```bash
terraform plan && terraform apply
DB_HOST=$(terraform output -raw db_host)
nc -vz -w 6 "$DB_HOST" 5432                                # from the Mac: must time out
psql -h "$DB_HOST" -U board -d board -c "select now();"    # from EC2
grep -c '"password"' terraform.tfstate
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Plan | `3 to add, 0 to change, 0 to destroy`. The database security group allowed 5432 from the web security group only. | `01-user-private-rds-plan.png` |
| Apply | Three resources added; outputs returned the RDS endpoint and database name `board`. | `02-user-private-rds-apply.png` |
| From my Mac | The TCP connection attempt to port 5432 timed out: the database is not reachable from the internet. | `03-user-mac-rds-timeout.png` |
| From EC2 | After installing the PostgreSQL client, `SELECT now();` returned one row. | `04-user-ec2-rds-query.png` |
| Break the rule | With the ingress port temporarily changed to 5433, the EC2 connection to 5432 returned `timeout expired`. | `05-user-ec2-rds-timeout.png` |
| Restore the rule | Back on 5432, the query returned one row again. | `06-user-ec2-rds-restored.png` |
| State is a secret | The password change applied in place, the terminal showed `(sensitive value)`, and the state file still contained two `"password"` lines. | `07-user-password-update-and-state-count.png` |

## Errors and troubleshooting

The only failure was the deliberate one: with the wrong ingress port the connection timed out rather than being refused, which is how a security group block looks. Restoring the correct port fixed it immediately.

## Security considerations

- The database has no public endpoint and accepts connections only from members of the web security group.
- `sensitive = true` hides the password in terminal output, but Terraform still stores it in `terraform.tfstate`. The state file and its backup are Git-ignored and stay on my machine.
- The password is passed in through an environment variable, not a committed file.

## Lessons learned

- Security-group-to-security-group rules describe *who* may connect, not *from where*.
- A timeout usually means a network rule is blocking the traffic; a refusal means nothing is listening.
- “Sensitive” in Terraform means hidden from the screen, not encrypted in state.

## Cleanup

The database was kept for Labs 9–11 and destroyed in Lab 12 without a final snapshot.

## Conclusion

The application now has a private database that only the web server can reach, and the lab made clear why Terraform state must be protected.
