# Lab 1 — AWS foundations: S3, VPC, EC2, and Application Load Balancer

[Lab guide](LAB.md)

**Date:** 16 November 2026 · **Environment:** AWS Console and AWS CLI, `eu-central-1` (Frankfurt) · **Scope:** Lab 0 and Labs A, B, C (Lab D excluded by the trainer)

## Objective

Verify AWS access, store and version objects in a private S3 bucket, build a custom VPC with a public Nginx web server on EC2, and put two web servers behind an internet-facing Application Load Balancer (ALB).

## Architecture

| Layer | Configuration |
|---|---|
| Region | `eu-central-1` (Frankfurt) |
| VPC | `10.0.0.0/16` with an internet gateway and a public route table |
| Subnets | Public subnet A `10.0.1.0/24` (web1) and public subnet B `10.0.2.0/24` (web2) in a second Availability Zone |
| Web tier | Two Amazon Linux 2023 `t3.micro` instances running Nginx on HTTP 80 |
| Load balancing | ALB `aws-club-alb` → target group `aws-club-http-tg` → web1 and web2 |
| Storage | Private S3 bucket `aws-club-wm-20261116` with versioning enabled |

Traffic path: browser → ALB (HTTP 80) → target group → Nginx on web1 or web2.

## Implementation

**Lab 0 — Identity.** Verified the CLI session with `aws sts get-caller-identity` and confirmed the IAM user `wael-lab` in the IAM console.

**Lab A — S3.** Created the bucket with public access blocked, uploaded `index.html` from the console and from the CLI, listed and downloaded it again, and enabled versioning.

```bash
aws s3 cp index.html s3://aws-club-wm-20261116/
aws s3 ls s3://aws-club-wm-20261116/
aws s3 cp s3://aws-club-wm-20261116/index.html downloaded-index.html
```

**Lab B — VPC, EC2, Nginx.** Created the VPC, internet gateway, public subnet, route table (`0.0.0.0/0` → internet gateway), key pair, and a security group allowing HTTP 80. Launched web1, connected over SSH with the `.pem` key, installed Nginx, and used `sub_filter` to replace the `__PRIVATE_IP__` and `__HOSTNAME__` placeholders in the page with each server's own values.

**Lab C — Load balancing.** Added the second public subnet in another Availability Zone, launched and configured web2 the same way, registered both instances in an HTTP 80 target group, created an ALB security group, and created the internet-facing ALB.

## Results

| Component | Result | Evidence |
|---|---|---|
| Identity | The CLI returned the management account and an assumed role; the IAM user `wael-lab` exists. | `PartA.png`, `PartB.png` |
| S3 | Private bucket created; `index.html` uploaded, listed, and downloaded with the CLI; *Show versions* listed two versions of `index.html`. | `A1-A2.png`, `A3-A4.png`, `A5.png` |
| Network | VPC, internet gateway, public subnet, route table, and security group created. | `B1.png`–`B6.png` |
| Web1 | Nginx served the AWS Club page with its own hostname and private IP `10.0.1.204`; the page also opened over mobile data. | `B7.png`–`B13.png` |
| Web2 | Second subnet and instance created; web2 served the same page with hostname `ip-10-0-2-12` and private IP `10.0.2.12`. | `C1.png`–`C3.png` |
| Target group | `aws-club-http-tg`: 2 registered, 2 healthy, 0 unhealthy. | `C4.png` |
| Load balancing | ALB security group and ALB created; requests through the ALB returned web1 (`10.0.1.204`) and web2 (`10.0.2.12`) on different requests. | `C5.png`, `C6.png`, `C7-1.png`, `C7-2.png` |

## Errors and troubleshooting

| Problem | Resolution |
|---|---|
| The console session used an assumed management-account role rather than the dedicated IAM user. | Verified identity through the CLI and confirmed the `wael-lab` user exists. This proves non-root access, although a console session as `wael-lab` itself is not shown. |
| Nginx showed its default page. | Copied the lab `index.html` into `/usr/share/nginx/html/` and confirmed the hostname substitution. |
| `nginx -t` warned about a duplicate `text/html` MIME type. | The warning is harmless; the configuration test passed. |
| The office Wi-Fi (FortiGuard) blocked the public IP. | Opened the page over mobile data, which showed the expected AWS Club page. |
| The optional `aws s3 sync` failed the first time. | Ran it from the correct working directory; upload, list, and download then succeeded. |

## Security considerations

- The S3 bucket kept *Block all public access* enabled; files were read with authenticated CLI calls only.
- The private SSH key stayed on my machine.
- Only HTTP 80 was open to the internet on the web tier.

## Lessons learned

- A public subnet is public because of its route to the internet gateway, not because of its name.
- A target group with health checks is what lets an ALB send traffic only to healthy servers.
- Versioning keeps every earlier copy of an object, which protects against accidental overwrites.

## Cleanup

After capturing the evidence I deleted the ALB, target group, EC2 instances, VPC resources, and checked S3 and Elastic IPs in the console. No post-cleanup screenshot was kept.

## Conclusion

All goals of Labs 0, A, B, and C were met: private versioned storage, a working web server in a custom VPC, and load balancing across two healthy servers in two Availability Zones.
