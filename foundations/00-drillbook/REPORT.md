# Lab 0 — Drillbook: Git, Docker, and AWS

[Lab guide](LAB.md)

**Date:** 7–14 November 2026 · **Environment:** macOS (bash), Docker Desktop, AWS CLI v2, personal AWS account in `eu-north-1`

## Objective

Build working habits for the rest of the training through twelve short drills: record and merge changes with Git, run and build containers with Docker, and launch, use, and fully remove AWS resources from the command line.

## Git drills

| Drill | What I did | Result |
|---|---|---|
| 1. Two commits | Created `drillbook-git`, set my name and email for this repository only, and committed the menu in two steps. | `Add the opening menu`, then `Add knafeh to the menu`. |
| 2. A branch is a label | Raised the latte price on `feature/prices` while adding mint tea on `main`, then merged. | Merge commit `Merge price update` joining both branches. |
| 3. Merge conflict | Renamed espresso on `main` and changed its price on another branch, then read and resolved the conflict markers by hand. | `Keep the new espresso name and the new price`: `short espresso | 3.00`. |
| 4. Ignore a secret, push to a folder | Ignored `.env` and `*.log`, accidentally tracked a log, then untracked it with `git rm --cached`. Pushed to a bare repository in a folder and cloned it. | `.env` never committed; the clone contains only `menu.txt` and `.gitignore`. |

Final history, identical in the original and the clone:

```text
* Stop tracking cafe.log
* Accidentally track a log
* Ignore env files and logs
*   Keep the new espresso name and the new price
|\
| * Raise espresso to 3.00
* | Rename espresso to short espresso
|/
*   Merge price update
|\
| * Raise the cardamom latte to 4.50
* | Add mint tea
|/
* Add knafeh to the menu
* Add the opening menu
```

## Docker drills

| Drill | What I did | Result | Evidence |
|---|---|---|---|
| 1. Run a container I did not build | Ran `drillbook-web` from a public image, reached it with curl, read its logs, and removed it. | The container was removed and the image stayed. | No screenshot kept |
| 2. Build an image | Built `menu-api:lab` from a Dockerfile and called `/health` and `/menu`. Changed the espresso price in `app.py` and rebuilt. | The running container still returned 2.5 until I replaced it; a new container from the rebuilt image served the change. `docker images` kept `menu-api:lab` (43.6 MB content). | `dockerdrill2.png` |
| 3. Writes inside a container | Wrote files in the container's own layer, in a named volume, and in a bind-mounted host folder, then removed the container and the volume. | The file in the container layer disappeared with the container; the bind-mounted `notes/log.txt` stayed on my disk with both lines. | `dockerdrill3.png` |
| 4. Two containers, one network | Started a static web service and the menu API with Compose and called the API from inside `web`. | `http://api:8000/menu` worked from `web`; `127.0.0.1:8000` inside `web` was refused, because localhost there is the web container itself. `docker compose down` removed both containers and the network. | `dockerdrill4.png` |

## AWS drills

| Drill | What I did | Result | Evidence |
|---|---|---|---|
| 1. Prove the CLI is me | Ran `aws sts get-caller-identity`, kept the profile, region, and owner in `lab-ids.sh`, and listed instances in the region. | The ARN was my IAM user, not root; `describe-instances` exited 0. | `1-firstdrill.png` |
| 2. Launch a machine and log in | Created a key pair and a security group allowing SSH from my IP only, launched an Amazon Linux 2023 instance with a user-data script, logged in, and stopped it. | `/var/tmp/drillbook.txt` contained `boot-ok`; the instance reached `stopped`. | `2-seconddrill.png` |
| 3. A private file and an expiring link | Created a bucket with public access blocked, uploaded `hello.txt`, tried the public URL, then created a presigned URL. | The public URL returned HTTP 403; the 120-second presigned URL opened the file. | `2-thriddrill.png` |
| 4. End with nothing running | Terminated the instance, deleted the security group, key pair, local `.pem`, the object, and the bucket, then checked each one. | Instance `terminated`; security group and key pair `NotFound`; bucket `404 Not Found`; no Elastic IPs. | `4-fourthdrill.png` |

## Errors and troubleshooting

| Problem | Resolution |
|---|---|
| `docker rm of scratch` failed: `of` was a typo, and Docker also refused to remove `scratch` because it was still running. | `docker rm -f scratch` stopped and removed it. |

## Security considerations

- I worked as an IAM user with a named profile, never as root.
- SSH was open to my IP only, the S3 bucket blocked all public access, and the file was shared only through a link that expired after two minutes.
- `.env` was ignored before it could ever be committed.
- The private key was deleted locally once the key pair was gone.

## Lessons learned

- Git history is a record I can read: small commits with clear messages, branches as labels, and conflicts resolved by reading both sides.
- Rebuilding an image does not change a running container; replacing the container does.
- Containers reach each other by service name; `localhost` is always the container itself.
- In AWS, every drill ends with deleting what I created and proving it is gone.

## Cleanup

All AWS resources from the drills were deleted and verified in Drill 4. Docker containers and the Compose network were removed; images were kept.

## Conclusion

The drills covered the daily basics of Git, Docker, and AWS and established the habit of verifying every result, including the cleanup.
