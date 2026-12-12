# Drillbook — Git, Docker, and AWS

The exercise sheet for the Drillbook: twelve short drills across Git, Docker, and AWS (EC2 and S3). Each drill lists the outcome, the steps, the expected output, and what to hand in.

## Git

### Drill 1 — Make two commits you can explain

**Time:** 25 min  
**Outcome:** You can create a repository, see what changed, and record a commit whose message says what the menu gained.  
**Hand in:** The output of git status and git log --oneline. Two commits, and a clean working tree.

#### 1. Create a repository and set your name in this repo only

> **Warning:** Use bash: macOS Terminal, Linux, or Git Bash on Windows. If a command contains << and your shell says it does not understand it, you are not in bash.

Work in a new folder. Do this outside this project, in your home directory.

```bash
mkdir -p "$HOME/drillbook-git"
cd "$HOME/drillbook-git"
git init
git config user.name "Your Name"
git config user.email "you@university.example"
git config --show-origin --local user.name
git config --show-origin --local user.email
```

Replace the name and email with yours before you run the config lines. The email does not have to be able to receive mail for this lab. Use the one you want on your commits anyway, so the habit is right.

**Expected output**

```text
file:.git/config    Your Name
file:.git/config    you@university.example
```

> **Note:** The origin says file: and the path ends in .git/config. That is this repository's config, not a global file in your home directory. A later project can use a different name without you hunting through machine settings.

#### 2. Write a menu and look at it before you commit

```bash
cat > menu.txt << 'EOF'
espresso | 2.50
cardamom latte | 4.00
EOF
git status
```

**Expected output**

```text
Untracked files:
        menu.txt

nothing added to commit but untracked files present
```

Untracked means Git can see the file and is not recording it yet. Nothing is staged. The index, which Git also calls the staging area, is still empty.

#### 3. Stage the file and make the first commit

```bash
git add menu.txt
git status
git commit -m "Add the opening menu"
git branch -M main
git status
git log --oneline
```

**Expected output**

```text
nothing to commit, working tree clean

a1b2c3d Add the opening menu
```

Your commit id will be different. The subject and the clean status should match. Newest commits are printed first. git branch -M main names the branch main even if your Git still starts on master.

> **Note:** If git commit opened an editor instead of finishing, you are in vim. Press Esc, type :q!, press Enter, and run the commit again with -m.

#### 4. Change one line and read the diff before the second commit

Open menu.txt in any editor and add a third line: knafeh | 5.50. Save the file. Then ask Git what changed before you record it.

```bash
git diff
git add menu.txt
git diff
git diff --staged
git commit -m "Add knafeh to the menu"
git log --oneline
git status
```

**Expected output**

```text
The first git diff shows one added line, knafeh | 5.50.
After git add, git diff prints nothing.
git diff --staged shows that same added line.
git log --oneline lists two commits, knafeh first.
git status says the working tree is clean.
```

git diff compares the working tree with the index. After you stage, those two match, so the first form goes quiet. git diff --staged compares the index with the last commit, which is the change you are about to record.

#### Say these out loud

- **Name the three places a change can be: the working tree, the index, and a commit. Which command moves a change from the first to the second?**  
  git add copies the current file into the index. git commit then records the index as a new commit. The working tree is the files you edit.
- **Why did git diff go quiet after git add, even though the commit had not happened yet?**  
  git diff with no flags compares the working tree to the index. Staging made them identical. The change was still uncommitted, which is why git diff --staged could still show it.
- **Where did git config store your name in this drill, and what did you avoid changing?**  
  It stored the name in .git/config for this repository only. You did not pass --global, so you did not change the settings for every repository on the machine.

#### Common mistakes

- A commit message that says "update" or "fix". Say what the menu gained.
- Running the commands in the wrong folder. pwd tells you where you are. git rev-parse --show-toplevel tells you which repository you are in.
- git commit with no -m opens an editor. Use the message from the drill, or finish the editor and save.
- Editing menu.txt and committing without reading git diff. The diff is how you check that you staged only what you meant.

**Checkpoint:** git status is clean, and git log --oneline shows exactly two commits: "Add knafeh to the menu" and then "Add the opening menu".

### Drill 2 — A branch is a label

**Time:** 30 min  
**Outcome:** You can do work on a branch, keep committing on main, and merge both sides without losing either change.  
**Hand in:** git log --oneline --graph --all, plus the contents of menu.txt.

#### 1. Start from the menu you already committed

```bash
cd "$HOME/drillbook-git"
git switch main
git status
cat menu.txt
```

**Expected output**

```text
On branch main
nothing to commit, working tree clean

espresso | 2.50
cardamom latte | 4.00
knafeh | 5.50
```

> **Warning:** If the menu does not match, and you are happy to set this repository back to the start of this drill, rewrite menu.txt to those three lines, then git add menu.txt and git commit -m "Align the menu with the branch drill". Do not do that in a repository you care about.

#### 2. Commit a price change on a new branch

A branch is a name that points at a commit. Creating one does not copy the folder. git switch -c creates the name and checks it out, so the next commit moves that name and not main.

```bash
git switch -c feature/prices
git branch --show-current
```

Open menu.txt and change only the cardamom latte price from 4.00 to 4.50. Save, then look at the diff. You want one changed line and nothing else.

```bash
git diff
git add menu.txt
git commit -m "Raise the cardamom latte to 4.50"
git log --oneline --decorate
```

**Expected output**

```text
feature/prices is ahead of main by the price commit.
main still points at "Add knafeh to the menu".
```

> **Note:** Older notes use git checkout -b feature/prices. It does the same thing. Use switch in this lab.

#### 3. Commit a different change on main

```bash
git switch main
cat menu.txt
```

The price you just committed is not on this branch. main never moved. Add mint tea as a new last line: mint tea | 2.00. Do not change the latte price on this branch. It is still 4.00 here, and that is what makes the histories diverge.

```bash
git diff
git add menu.txt
git commit -m "Add mint tea"
git log --oneline --all --graph --decorate
```

**Expected output**

```text
The graph shows main and feature/prices splitting after "Add knafeh to the menu". One side has the mint tea commit. The other has the price commit.
```

#### 4. Merge the price branch and read the result

You are on main. Merging feature/prices brings that commit in. This cannot be a fast-forward: each branch has a commit the other does not, so Git creates a merge commit with two parents.

```bash
git merge feature/prices -m "Merge price update"
cat menu.txt
git log --oneline --graph --all
```

**Expected output**

```text
espresso | 2.50
cardamom latte | 4.50
knafeh | 5.50
mint tea | 2.00

The graph joins. The merge commit sits above both "Add mint tea" and "Raise the cardamom latte to 4.50".
```

The latte is 4.50 and mint tea is present. Git could combine them because the two branches edited different lines. If Git stopped with a conflict, the two branches touched the same line. Look at drill 3 for how to read the markers, or run git merge --abort and redo the edits so only the price changes on the feature branch and only mint tea is added on main.

#### Say these out loud

- **What is a branch, if it is not a second copy of the folder?**  
  A branch is a movable label pointing at a commit. The commits are the history. Switching branches moves your files to match the commit that label points at.
- **Why was this merge not a fast-forward?**  
  main had the mint tea commit, and feature/prices had the price commit. Neither label was a simple ancestor of the other, so Git wrote a merge commit with two parents.
- **After the merge, does feature/prices still exist?**  
  Yes. Merging does not delete the branch label. The commits are also reachable from main now. Deleting the label later would not delete those commits.

#### Common mistakes

- Editing before git branch --show-current. The price change belongs on feature/prices, and mint tea belongs on main.
- Changing the same line on both branches. This drill is about a clean merge. The conflict is the next drill, on purpose.
- Starting a merge with uncommitted edits. Commit or stash first. git status should be clean before git merge.

**Checkpoint:** menu.txt has the 4.50 latte and mint tea, and git log --oneline --graph --all shows a merge commit joining the two branches.

### Drill 3 — Read a merge conflict out loud

**Time:** 35 min  
**Outcome:** You can recognize conflict markers, keep both intentions, and finish the merge with no markers left in the file.  
**Hand in:** git status, and a grep that prints nothing for conflict markers.

#### 1. Confirm the menu, then make two branches that edit the same line

```bash
cd "$HOME/drillbook-git"
git switch main
git status
cat menu.txt
```

**Expected output**

```text
On branch main
nothing to commit, working tree clean

espresso | 2.50
cardamom latte | 4.50
knafeh | 5.50
mint tea | 2.00
```

One branch renames espresso. The other changes its price. Both rewrite the first line, which is the collision.

```bash
git switch -c feature/rename-espresso
printf '%s\n' 'short espresso | 2.50' 'cardamom latte | 4.50' 'knafeh | 5.50' 'mint tea | 2.00' > menu.txt
git add menu.txt
git commit -m "Rename espresso to short espresso"

git switch main
git switch -c feature/price-espresso
printf '%s\n' 'espresso | 3.00' 'cardamom latte | 4.50' 'knafeh | 5.50' 'mint tea | 2.00' > menu.txt
git add menu.txt
git commit -m "Raise espresso to 3.00"
```

#### 2. Merge, and expect Git to stop

```bash
git switch feature/rename-espresso
git merge feature/price-espresso
git status
```

**Expected output**

```text
Automatic merge failed; fix conflicts and then commit the result.

Unmerged paths:
        both modified:   menu.txt
```

A failed merge is the result of this step, not a mistake. Git has paused in the middle of the merge. The branch you are on is still feature/rename-espresso, which is what HEAD means while you resolve it.

#### 3. Read the markers out loud, then keep both intentions

Open menu.txt. The first line area should look like this. The other lines may already be merged, or they may sit inside the markers if your Git marked a wider region. Either way, read the markers.

**Expected output**

```text
<<<<<<< HEAD
short espresso | 2.50
=======
espresso | 3.00
>>>>>>> feature/price-espresso
```

- Everything between <<<<<<< and ======= is the branch you are on (HEAD, feature/rename-espresso).
- Everything between ======= and >>>>>>> is the branch you merged in (feature/price-espresso).
- The names in the markers are there so you can say which side you are looking at.

Both branches had a point. Keep the new name and the new price. The file, with no markers left, should be exactly:

```bash
printf '%s\n' 'short espresso | 3.00' 'cardamom latte | 4.50' 'knafeh | 5.50' 'mint tea | 2.00' > menu.txt
grep -n '<<<<<<' menu.txt || echo "no conflict markers"
```

**Expected output**

```text
no conflict markers
```

> **Warning:** Git will let you commit a file that still contains <<<<<<<. That is a broken menu with the conflict pasted into history. Grep before you commit.

#### 4. Finish the merge, then move main forward

```bash
git add menu.txt
git status
git commit -m "Keep the new espresso name and the new price"
git switch main
git merge feature/rename-espresso
cat menu.txt
git status
```

**Expected output**

```text
The status before the commit no longer says "Unmerged paths".
The merge onto main says "Fast-forward".
The first line of menu.txt is "short espresso | 3.00".
git status is clean.
```

> **Note:** Drill 2 needed a merge commit because the two sides had diverged in both directions. Here, main had not moved, so it could fast-forward: the main label slid forward to the commit you had already made. No extra merge commit.

#### Say these out loud

- **During the conflict, which branch is HEAD?**  
  feature/rename-espresso, because that is the branch you had checked out when you ran git merge. HEAD means the commit you are on, not "the branch that is more correct".
- **What does a leftover <<<<<<< in a file mean a week later?**  
  Someone finished the merge without resolving it. Git does not understand the menu. It only checks that you staged the file. The markers are ordinary text once they are committed.
- **When is git merge --abort the right command?**  
  When you are lost in the middle of a merge and want the branch back to how it was before the merge started. It is safer than guessing. After it, you can try the merge again.

#### Common mistakes

- Using git checkout --theirs or --ours without reading the file. Those commands throw one side away. This drill is about reading the markers.
- Committing while the status still says "Unmerged paths". git add the resolved file first.
- Deleting one side of the conflict and also deleting knafeh or mint tea. Keep one copy of every shared line.

**Checkpoint:** grep -n '<<<<<<' menu.txt prints nothing, git status is clean, and you are on main with short espresso priced at 3.00.

### Drill 4 — Ignore a secret, then push to a folder

**Time:** 40 min  
**Outcome:** You can keep a file on disk without tracking it, and you can push to and clone from a second copy of the repository on this machine.  
**Hand in:** diff of the two git logs showing they match, and ls showing the clone has no .env file.

#### 1. Ignore a fake token before it is ever committed

```bash
cd "$HOME/drillbook-git"
git switch main
git status
```

Pretend a teammate dropped a local config in the folder. The token below is fake. Use it anyway so you can see the mechanism. Never paste a real token into a file you might commit, even once.

```bash
printf '%s\n' 'API_TOKEN=demo-not-real' > .env
printf '%s\n' '.env' '*.log' > .gitignore
git status
git check-ignore -v .env
```

**Expected output**

```text
Untracked files:
        .gitignore

.gitignore:1:.env    .env
```

.env is missing from git status because the new ignore rule already matches it. Ignore rules apply to untracked files immediately. .gitignore itself is a normal file, and it is still untracked until you add it.

```bash
git add .gitignore
git commit -m "Ignore env files and logs"
git status
```

#### 2. Track a log by mistake, then stop tracking it without deleting it

Ignore rules do not untrack a file that is already in the repository. You are about to make that mistake on purpose, then undo the tracking.

```bash
printf '%s\n' 'started' > cafe.log
git add -f cafe.log
git commit -m "Accidentally track a log"
git rm --cached cafe.log
git status
ls cafe.log
git commit -m "Stop tracking cafe.log"
git status
git log --oneline -- cafe.log
```

**Expected output**

```text
ls still prints cafe.log. The file is on disk.
After the second commit, git status is clean and cafe.log is not listed.
git log -- cafe.log still shows "Accidentally track a log".
```

> **Note:** git add -f means "track this even though a rule ignores it". That is how the accident happens. git rm --cached removes the file from the index and leaves the working tree alone. The old commit still contains the file. Ignoring is not erasing history. If the token had been real, you would revoke it. Deleting the file from the latest commit would not be enough.

#### 3. Use a bare folder as the remote

A remote is another repository you can push to. GitHub is one. A bare repository on this machine is enough to learn push and clone, and it does not need an account. Bare means the folder holds Git's database and no working tree of its own.

```bash
git init --bare "$HOME/drillbook-git.git"
git remote add origin "$HOME/drillbook-git.git"
git remote -v
git push -u origin main
```

**Expected output**

```text
origin points at the bare folder, twice: one fetch URL and one push URL.
The push says it created a new branch, main, and set it as the upstream.
```

> **Warning:** If git remote add says the remote already exists, you have done this step before. git remote remove origin, then add it again. If the bare folder is a previous attempt and you want to start that part over, remove only $HOME/drillbook-git.git, the folder you created for this drill.

#### 4. Clone it somewhere else and prove what did not travel

```bash
git clone "$HOME/drillbook-git.git" "$HOME/drillbook-git-clone"
cd "$HOME/drillbook-git-clone"
git log --oneline
ls -a
git -C "$HOME/drillbook-git" log --oneline > /tmp/drillbook-log-a.txt
git -C "$HOME/drillbook-git-clone" log --oneline > /tmp/drillbook-log-b.txt
diff /tmp/drillbook-log-a.txt /tmp/drillbook-log-b.txt && echo "histories match"
```

**Expected output**

```text
The clone's log shows the same subjects as the original.
ls -a does not list .env.
diff prints nothing, then the shell prints "histories match".
menu.txt is present. cafe.log is not in the working tree.
```

The clone received commits, not your untracked files. .env was never committed, so it stayed in the original folder. cafe.log was committed and then removed, so the clone has the removal too. The accidental commit is still in git log -- cafe.log inside the clone. That is the history traveling with you.

#### Say these out loud

- **Why is a bare folder a fair stand-in for a host like GitHub in this lab?**  
  Push and clone talk to a repository, not to a website. The bare folder is a repository with no working files of its own, which is the shape a hosting service stores. The commands you practiced are the same ones you will use when origin is a URL.
- **Why didn't .env show up in the clone?**  
  It was never part of a commit. Clone copies commits. An ignore rule only affects what Git offers to add. It is not a deletion, and it is not encryption.
- **What did git rm --cached refuse to do?**  
  It refused to delete cafe.log from disk. It removed the file from the index so the next commit would stop tracking it. The earlier commit still has the contents.

#### Common mistakes

- Putting a real token in .env "just to test", then committing before the ignore file exists. Write the ignore rule first. And use a fake token.
- Expecting .gitignore to hide a file that is already tracked. You need git rm --cached, then a new commit.
- Quoting the tilde, as in "~/drillbook-git.git", inside a command that does not expand it. This drill uses $HOME so the path is expanded by the shell.
- Looking only at the latest commit and declaring the leaked file gone. git log -- cafe.log is the check.

**Checkpoint:** The two logs match, the clone has no .env, cafe.log is still on disk in the original folder, and git status there is clean.

## Docker

### Drill 1 — Run a container you did not build

**Time:** 25 min  
**Outcome:** You can start a container, reach it from your machine, read its logs, and remove it without removing the image.  
**Hand in:** The 200 from curl, then docker ps showing that drillbook-web is gone.

#### 1. Check that the daemon answers

Install Docker Desktop or Docker Engine before this session if docker is not a command. The prep page has the link.

```bash
docker version
```

**Expected output**

```text
A Client section and a Server section.
The Server section includes a Version line.
```

> **Warning:** If you only see the client, and the server section says it cannot connect, the Docker daemon is not running. Start Docker Desktop, or start the engine, and run docker version again. Do not chmod the Docker socket to world-writable to get past this.

#### 2. Run a container that exits, and throw the container away

```bash
docker pull hello-world
docker run --rm hello-world
```

**Expected output**

```text
Hello from Docker!
```

An image is the packed filesystem and the start command. A container is a running or exited instance of an image. --rm deletes the container when it exits. The hello-world image is still on disk, which you can see with docker images hello-world.

#### 3. Publish a port and curl nginx

nginx inside the container listens on port 80. Your machine will listen on port 8088 and forward to it. The order is host port, then container port.

```bash
docker run -d --name drillbook-web -p 8088:80 nginx:alpine
docker ps
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8088/
```

**Expected output**

```text
docker ps lists drillbook-web.
The PORTS column contains 0.0.0.0:8088->80/tcp, or 127.0.0.1:8088->80/tcp.
curl prints 200.
```

- -d runs it in the background and prints the container id.
- --name gives you a name so you do not have to copy the id.
- -p 8088:80 publishes container port 80 on your port 8088.

> **Note:** If curl cannot connect and the error mentions the address already in use, port 8088 is taken. Remove this container and repeat with -p 8090:80, then curl port 8090. Write down the port you actually used.

#### 4. Read the logs and run a command inside the container

```bash
docker logs drillbook-web
docker exec drillbook-web ls /usr/share/nginx/html
```

**Expected output**

```text
The logs include a GET / from the curl you just ran.
ls prints index.html, the default page nginx ships with.
```

docker exec starts a second process in the same container. You did not open a shell you have to remember to exit. The container's main process is still nginx.

#### 5. Stop and remove the container, and notice the image is still there

```bash
docker stop drillbook-web
docker rm drillbook-web
docker ps -a --filter name=drillbook-web
docker images nginx
```

**Expected output**

```text
docker ps -a prints no container named drillbook-web.
docker images nginx still lists nginx, with the alpine tag.
```

Stopping a container stops its process. Removing it deletes that instance. The image stays, so the next run does not download nginx again. Leaving the container around is how a later drill ends up with "name already in use".

#### Say these out loud

- **You stopped and removed the container. Is the nginx image gone?**  
  No. The image is the template. The container was one run of that template. docker images nginx still lists it.
- **Why is the port map 8088:80 and not 80:8088?**  
  The left side is the port on your machine. The right side is the port the process listens on inside the container. nginx is listening on 80 in there. You chose 8088 so you do not need to bind to port 80 on the host, which often requires extra privileges.
- **What did --rm change on the hello-world run?**  
  It deleted the container when the process exited. It did not delete the image.

#### Common mistakes

- Curling port 80 because that is the port you remember from the image. Curl the host port, the left side of -p.
- A daemon that is not running. docker version must show a Server section before the rest of the session is worth starting.
- Opening the Docker socket to every user on the machine. If you cannot run docker, ask for access to the daemon. Do not chmod 777 /var/run/docker.sock.

**Checkpoint:** You saw curl print 200, and docker ps -a --filter name=drillbook-web no longer lists that container.

### Drill 2 — Build an image from a Dockerfile

**Time:** 40 min  
**Outcome:** You can build an image for a small Python service, publish its port, and replace a running container after a code change.  
**Hand in:** curl of /menu showing North Gate Cafe and three items, then again after the price change.

#### 1. Create the menu API

This service answers two URLs, /health and /menu. It uses only the Python standard library, so the image does not need a package install. The cafe name comes from the environment, which means two containers from the same image can introduce themselves differently.

Save the file as ~/drillbook-docker/menu-api/app.py. The same file is in this repository at student-labs/docker/menu-api/app.py if you cloned it. Read it once before you build. The listen address is 0.0.0.0 on purpose: inside a container, 127.0.0.1 would accept connections only from inside that container, and the published port would sit there unused.

```bash
mkdir -p "$HOME/drillbook-docker/menu-api"
cd "$HOME/drillbook-docker/menu-api"
```

**File: `menu-api/app.py`**

```
#!/usr/bin/env python3
"""Menu API for the Docker drills. Uses the Python standard library only."""

import json
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

MENU = [
    {"id": "espresso", "name": "Espresso", "price": 2.5},
    {"id": "cardamom-latte", "name": "Cardamom latte", "price": 4.5},
    {"id": "knafeh", "name": "Knafeh", "price": 5.5},
]

class Handler(BaseHTTPRequestHandler):
    def do_GET(self) -> None:
        cafe = os.environ.get("CAFE_NAME", "Drillbook Cafe")
        if self.path == "/health":
            self._send(200, {"ok": True, "cafe": cafe})
        elif self.path == "/menu":
            self._send(200, {"cafe": cafe, "items": MENU})
        else:
            self._send(404, {"error": "not found"})

    def _send(self, status: int, payload: dict[str, object]) -> None:
        body = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, fmt: str, *args: object) -> None:
        print("%s - %s" % (self.address_string(), fmt % args), flush=True)

if __name__ == "__main__":
    port = int(os.environ.get("PORT", "8000"))
    server = ThreadingHTTPServer(("0.0.0.0", port), Handler)
    print(f"listening on {port}", flush=True)
    server.serve_forever()
```

#### 2. Write the Dockerfile and ignore a few files

Put the Dockerfile next to app.py. EXPOSE writes down which port the process listens on. It does not publish that port. Publishing is the -p flag at run time. The JSON form of CMD runs Python without a shell in the middle.

**File: `menu-api/Dockerfile`**

```
FROM python:3.12-slim

WORKDIR /app
COPY app.py .
ENV PORT=8000
EXPOSE 8000
CMD ["python", "-u", "app.py"]
```

**File: `menu-api/.dockerignore`**

```
.git
.env
*.log
```

> **Note:** .dockerignore keeps the build from sending .git, .env, and logs to the Docker daemon. The image should contain the application, not your local clutter. There is no .env in this folder yet. The rule is there before the file exists, which is the same habit as the Git drill.

#### 3. Build the image and prove EXPOSE did not publish anything

```bash
docker build -t menu-api:lab .
docker image history menu-api:lab
docker run -d --name menu-api-closed menu-api:lab
curl -sS --connect-timeout 3 http://127.0.0.1:8000/menu || echo "no connection"
docker rm -f menu-api-closed
```

**Expected output**

```text
The build finishes and names the image menu-api:lab.
docker image history shows a row whose CREATED BY mentions COPY app.py . and rows that come from the Python base image. The ids will not match a classmate's.
curl fails, and the shell prints "no connection".
```

The container was running. Your machine had no route to it, because you did not publish a port. The second build of this image, after a code change, should be quicker and should not download Python again. Docker reuses the base layers.

#### 4. Publish the port and read the menu

```bash
docker run -d --name menu-api -p 8000:8000 -e CAFE_NAME="North Gate Cafe" menu-api:lab
curl -s http://127.0.0.1:8000/health
curl -s http://127.0.0.1:8000/menu
docker logs menu-api
```

**Expected output**

```text
{"ok": true, "cafe": "North Gate Cafe"}

The menu JSON includes "cafe": "North Gate Cafe" and three items: Espresso at 2.5, Cardamom latte at 4.5, Knafeh at 5.5. One line of JSON is fine.

docker logs includes "listening on 8000" and the GET lines from curl.
```

#### 5. Change the price and notice the running container does not change

In app.py, change the espresso price from 2.5 to 3.0. Save the file. Rebuild, then curl the container that is already running before you replace it.

```bash
docker build -t menu-api:lab .
curl -s http://127.0.0.1:8000/menu
docker rm -f menu-api
docker run -d --name menu-api -p 8000:8000 -e CAFE_NAME="North Gate Cafe" menu-api:lab
curl -s http://127.0.0.1:8000/menu
docker rm -f menu-api
docker images menu-api
```

**Expected output**

```text
The curl before docker rm still shows espresso at 2.5.
The curl after the new container starts shows espresso at 3.0.
docker images menu-api still lists menu-api:lab after the container is gone.
```

Building an image does not edit a container that is already running. The tag menu-api:lab moved to the new image. The old container kept running the old filesystem until you removed it. Leave the container removed so port 8000 is free for the Compose drill. The image stays.

#### Say these out loud

- **What is the difference between the image menu-api:lab and the container named menu-api?**  
  menu-api:lab is the image tag, a name for a built snapshot. menu-api is the name of one container created from it. You can remove the container and still have the image. You can run a second container from the same image with a different name and a different CAFE_NAME.
- **Why did the first curl after the rebuild still show 2.5?**  
  That process was still the old container, started before the rebuild. The new image was only used when you ran docker run again.
- **What does EXPOSE actually do?**  
  It documents the port in the image metadata. It does not publish the port on your machine. The closed container was the demonstration: the process was running, and curl could not reach it until -p.

#### Common mistakes

- Building from the wrong directory, so Docker cannot find the Dockerfile or app.py. pwd should be ~/drillbook-docker/menu-api for the build in this drill.
- Forgetting -p and concluding the application is broken. Check docker ps for a port mapping first.
- Editing app.py on the host and expecting the running container to notice. Nothing is mounted into the container in this drill. A rebuild and a new container are how this image gets updated. Volumes are the next drill.

**Checkpoint:** The second menu curl showed espresso at 3.0, the container named menu-api is gone, and docker images still lists menu-api:lab.

### Drill 3 — Writes inside a container disappear

**Time:** 30 min  
**Outcome:** You can predict what survives a container replacement, and you can mount a volume or a host folder when you want a file to survive.  
**Hand in:** The cat that still prints "shift two" after the container was removed, and the host file that contains both lines.

#### 1. Write a file into a container, then throw the container away

alpine is a small image with a shell and almost nothing else. sleep 1h keeps the container alive so you can docker exec into it. The file you write lives in that container's writable layer.

```bash
docker rm -f scratch 2>/dev/null || true
docker run -d --name scratch -w /notes alpine sleep 1h
docker exec scratch sh -c 'echo "shift one" > /notes/log.txt'
docker exec scratch cat /notes/log.txt
docker rm -f scratch
docker run -d --name scratch -w /notes alpine sleep 1h
docker exec scratch cat /notes/log.txt || echo "the file is gone"
```

**Expected output**

```text
The first cat prints "shift one".
The second cat fails, and the shell prints "the file is gone".
```

docker rm deleted the writable layer with the container. A new container from the same image starts from the image, not from the files the previous container wrote.

#### 2. Put the file on a named volume

A volume is storage Docker manages, separate from any one container. The mount -v drillbook-notes:/notes attaches that storage at /notes.

```bash
docker rm -f scratch
docker volume create drillbook-notes
docker run -d --name scratch -w /notes -v drillbook-notes:/notes alpine sleep 1h
docker exec scratch sh -c 'echo "shift two" > /notes/log.txt'
docker rm -f scratch
docker run -d --name scratch -w /notes -v drillbook-notes:/notes alpine sleep 1h
docker exec scratch cat /notes/log.txt
```

**Expected output**

```text
shift two
```

The second container is new. The file is there because it was on the volume, and the volume was mounted again. The container was never the place the file lived.

#### 3. Bind-mount a normal folder from your machine

A bind mount uses a path you can open in an editor. The same bytes are visible inside the container and on the host. This is the usual way to work on code without rebuilding for every change, and it is also how a container can be given access to more of your disk than you meant.

```bash
mkdir -p "$HOME/drillbook-docker/notes"
docker rm -f scratch
docker run -d --name scratch -v "$HOME/drillbook-docker/notes:/notes" alpine sleep 1h
docker exec scratch sh -c 'echo "from the container" >> /notes/log.txt'
cat "$HOME/drillbook-docker/notes/log.txt"
printf '%s\n' 'from the host' >> "$HOME/drillbook-docker/notes/log.txt"
docker exec scratch cat /notes/log.txt
```

**Expected output**

```text
Both cats show:
from the container
from the host
```

#### 4. Remove the container and the volume, and see what is left

```bash
docker rm -f scratch
docker volume rm drillbook-notes
ls "$HOME/drillbook-docker/notes/log.txt"
```

**Expected output**

```text
The volume is removed.
ls still prints the path to log.txt in your home directory.
```

The bind-mounted file was never on the volume. Deleting the volume did not delete it. Delete ~/drillbook-docker/notes yourself if you want the host file gone. That is an ordinary file delete, not a Docker command.

> **Warning:** Do not bind-mount / or your home directory into a container to "make it easier". The process inside would be able to read and write that tree. Mount the one folder the lab needs.

#### Say these out loud

- **Name the three places a file lived in this drill.**  
  The container's writable layer (shift one, deleted with the container), a named volume (shift two, deleted only when you removed the volume), and a folder on the host (the bind mount, still there after Docker cleanup).
- **You docker rm a container that had no volume and no bind mount. Is a file you wrote inside it still there?**  
  No. That write was in the container's writable layer. Removing the container removes that layer.
- **Why is a bind mount useful while you are editing code, and risky if the path is too wide?**  
  The process and your editor share one folder, so you can change a file without rebuilding. The same mechanism grants the container whatever the mounted path contains. A narrow path is the whole point.

#### Common mistakes

- Expecting docker volume rm to work while scratch is still running and mounted. Remove the container first.
- Looking for the volume file with ls in your project folder. A named volume is not a subdirectory of the place you ran the command. Docker stores it. The bind mount is the one with a normal path.
- Quoting the redirection inside docker exec without sh -c, so the host shell creates the file locally instead of in the container.

**Checkpoint:** After a new container mounted the same volume, cat printed shift two. After cleanup, the host file under ~/drillbook-docker/notes is still there, and docker volume ls does not list drillbook-notes.

### Drill 4 — Two containers, one network

**Time:** 40 min  
**Outcome:** You can start the menu API and a static page with Compose, and you can call one service from the other by its service name.  
**Hand in:** The wget output from inside the web container, and the failed wget to 127.0.0.1 that explains the localhost trap.

#### 1. Lay out the folder

Compose starts from the directory that holds the compose file. You want this shape under your home directory:

**Expected output**

```text
drillbook-docker/
  compose.yaml
  menu-api/
    app.py
    Dockerfile
    .dockerignore
  web/
    index.html
```

If drill 2 is done, menu-api is already there. If espresso is still 3.0 from that drill, put it back to 2.5 so this drill matches the file below, or leave it. The price is not what this drill is about. The files are also in student-labs/docker.

```bash
mkdir -p "$HOME/drillbook-docker/menu-api" "$HOME/drillbook-docker/web"
cd "$HOME/drillbook-docker"
```

**File: `menu-api/app.py`**

```
#!/usr/bin/env python3
"""Menu API for the Docker drills. Uses the Python standard library only."""

import json
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

MENU = [
    {"id": "espresso", "name": "Espresso", "price": 2.5},
    {"id": "cardamom-latte", "name": "Cardamom latte", "price": 4.5},
    {"id": "knafeh", "name": "Knafeh", "price": 5.5},
]

class Handler(BaseHTTPRequestHandler):
    def do_GET(self) -> None:
        cafe = os.environ.get("CAFE_NAME", "Drillbook Cafe")
        if self.path == "/health":
            self._send(200, {"ok": True, "cafe": cafe})
        elif self.path == "/menu":
            self._send(200, {"cafe": cafe, "items": MENU})
        else:
            self._send(404, {"error": "not found"})

    def _send(self, status: int, payload: dict[str, object]) -> None:
        body = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, fmt: str, *args: object) -> None:
        print("%s - %s" % (self.address_string(), fmt % args), flush=True)

if __name__ == "__main__":
    port = int(os.environ.get("PORT", "8000"))
    server = ThreadingHTTPServer(("0.0.0.0", port), Handler)
    print(f"listening on {port}", flush=True)
    server.serve_forever()
```

**File: `menu-api/Dockerfile`**

```
FROM python:3.12-slim

WORKDIR /app
COPY app.py .
ENV PORT=8000
EXPOSE 8000
CMD ["python", "-u", "app.py"]
```

**File: `menu-api/.dockerignore`**

```
.git
.env
*.log
```

**File: `web/index.html`**

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>North Gate Cafe</title>
    <style>
      body {
        font-family: Georgia, serif;
        max-width: 36rem;
        margin: 3rem auto;
        padding: 0 1rem;
        line-height: 1.5;
      }
      h1 { font-weight: 500; }
    </style>
  </head>
  <body>
    <h1>North Gate Cafe</h1>
    <p>This page is a file. Nginx is serving it. The page does not know the menu.</p>
    <p>
      The menu is the other container. From your browser, open
      <a href="http://127.0.0.1:8000/menu">http://127.0.0.1:8000/menu</a>.
      That link works on your laptop because Compose published both ports.
      It does not work from inside this container. The next steps show why.
    </p>
  </body>
</html>
```

**File: `compose.yaml`**

```
services:
  api:
    build: ./menu-api
    image: menu-api:lab
    ports:
      - "8000:8000"
    environment:
      PORT: "8000"
      CAFE_NAME: "North Gate Cafe"
  web:
    image: nginx:alpine
    ports:
      - "8088:80"
    volumes:
      - ./web:/usr/share/nginx/html:ro
    depends_on:
      - api
```

> **Note:** depends_on waits until the api container has started. It does not wait until Python is listening. If a later command fails immediately with a connection error, wait two seconds and run it again.

#### 2. Start both services

```bash
cd "$HOME/drillbook-docker"
docker compose up -d --build
docker compose ps
```

**Expected output**

```text
Both services are running.
web publishes 8088 on the host.
api publishes 8000 on the host.
```

If Docker says the port is allocated, a container from an earlier drill is still bound to it. docker ps shows the name. Stop and remove that container, or run docker compose down in this folder and start again.

```bash
curl -s -o /dev/null -w 'web %{http_code}\n' http://127.0.0.1:8088/
curl -s http://127.0.0.1:8000/menu
```

**Expected output**

```text
web 200
The menu JSON names North Gate Cafe.
```

Open http://127.0.0.1:8088/ in a browser as well. The page tells you it does not know the menu. That is honest: nginx is serving a file, and the API is a different container.

#### 3. Call the API by its service name, then try localhost and watch it fail

Compose puts both containers on one network. On that network the name api is the API container. The name web is the nginx container. localhost inside web is web itself, not your laptop, and not the API.

```bash
docker compose exec web wget -q -O - http://api:8000/menu
docker compose exec web wget -q -O - http://127.0.0.1:8000/menu || echo "localhost inside web is not the API"
```

**Expected output**

```text
The first wget prints the menu JSON.
The second wget fails. The error mentions a connection failure to 127.0.0.1, and the shell prints "localhost inside web is not the API".
```

From your laptop, 127.0.0.1:8000 works because Compose published the port on the host. From inside web, nothing is listening on port 8000. The page you opened in the browser works for the same host-port reason. A link in that HTML is not evidence that the containers can use localhost to find each other.

#### 4. Read the API logs, then shut the stack down

```bash
docker compose logs api
docker compose down
docker compose ps
```

**Expected output**

```text
The api logs include the requests from curl and from wget.
After down, docker compose ps prints no running services. The header may remain. There should be no rows for api or web.
```

docker compose down removes the containers and the network this file created. The images remain, including menu-api:lab and nginx. That is the same split you saw in the first drill. Do not prune images to "clean up" unless you want Docker to download them again next time.

#### Say these out loud

- **Why does the name api resolve inside the web container?**  
  Compose created a network for this project and registered each service name on it. web can connect to api:8000 the way a browser connects to a hostname. The hostname is the service name in the compose file, not the container's random id.
- **Why doesn't 127.0.0.1:8000 inside web reach the API?**  
  127.0.0.1 always means "this network namespace". Inside web, that is the nginx container. The API is a different container. Publishing 8000 on your laptop does not make that port exist inside web.
- **What did depends_on wait for?**  
  It waited for the api container to start. It did not wait for Python to accept connections. A health check would be the next step if the service needed that, and this lab does not add one.

#### Common mistakes

- Running docker-compose with the hyphen when only the Compose plugin is installed, or the reverse. This lab uses docker compose, the v2 plugin. docker compose version should print a version.
- Editing compose.yaml so the web container uses localhost to find the API. That is the mistake the drill is there to show.
- Leaving the stack up and then wondering why the next attempt cannot bind port 8000. docker compose down is part of the drill.

**Checkpoint:** From inside web, wget to http://api:8000/menu printed the menu, wget to http://127.0.0.1:8000/menu failed, and docker compose ps is empty after down.

## AWS — EC2 and S3

### Drill 1 — Prove the CLI is you

**Time:** 30 min  
**Outcome:** You can show which account and region the CLI will change, before you create anything that costs money.  
**Hand in:** aws sts get-caller-identity, with nothing secret in the paste. This command does not print the access key. If the Arn contains :root, stop and fix that before drill 2.

#### 1. Install AWS CLI v2 and choose the account

Install AWS CLI v2 from the official guide: [Installing or updating the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). Then check the version.

```bash
aws --version
```

**Expected output**

```text
The string starts with aws-cli/2.
```

Use the account your instructor named. A university sandbox or an AWS Academy Learner Lab is the right place. Do not use an employer account. Do not stay signed in as the root user to do the drills.

- Own account, used only for this course: in the console, create an IAM user for yourself. Attach AmazonEC2FullAccess and AmazonS3FullAccess only if this account holds no other data. If the account holds anything else, stop and ask for a narrower policy. Do not attach AdministratorAccess because a lab sheet mentioned AWS.
- Create an access key for the Command Line Interface. Put it into aws configure in the next step, then close the dialog. Do not paste the secret into chat, a slide, a screenshot, or a git repository.
- AWS Academy or another lab portal: skip creating a user and skip creating an access key. The portal gives you temporary credentials and a region. Use those. They expire. Do the cleanup drill before they do.
- Root user, if you have one: turn on multi-factor authentication, create the IAM user, then sign out of root. Root is not the user for these drills.

> **Note:** If you can open Billing, create a monthly cost budget with an email alert before drill 2. Use the limit your instructor names, or a small limit you would notice. Search the console for Budgets. Sandbox portals often hide billing. In that case the portal's timer is your budget. Free tier terms change. Read [the current AWS Free Tier page](https://aws.amazon.com/free/) and the price shown next to the instance type before you launch anything. This lab uses one t3.micro and one tiny text file.

#### 2. Configure a profile, or use the portal's temporary credentials

Pick one path. Do not do both.

Path A, an IAM user you just created. aws configure writes the key into ~/.aws/credentials under the profile name. Leave the key there. Do not copy that file into a project.

```bash
aws configure --profile drillbook
```

**Expected output**

```text
Access Key ID: the key id from the console
Secret Access Key: the secret, typed once
Default region name: us-east-1, unless your instructor named a different region
Default output format: json
```

Path B, temporary credentials from a lab portal. The portal shows export lines for AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, and AWS_SESSION_TOKEN. Paste those into this terminal. Do not also set AWS_PROFILE to drillbook. A profile that does not exist would hide the credentials you just exported.

> **Note:** Use one region for the whole lab. If the portal or your instructor named one, use that everywhere, including the console region selector. If nobody named one, use us-east-1. Resources created in another region are invisible until you switch the console to match, which is how instances get forgotten.

#### 3. Write a small file of lab variables and ask who you are

Choose a short owner id: letters, digits, and hyphens, no spaces. Your university username is a good choice. It keeps your instance and key pair distinct if the account is shared. Run one of the two blocks below, not both. Replace your-username before you run it. On path B, set AWS_REGION to the region the portal gave you instead of us-east-1.

*Path A, IAM user profile*

```bash
export LAB_OWNER="your-username"
export AWS_REGION="us-east-1"
export AWS_PROFILE=drillbook
mkdir -p "$HOME/drillbook-aws"
cat > "$HOME/drillbook-aws/lab-ids.sh" << EOF
export AWS_PROFILE=drillbook
export AWS_REGION=$AWS_REGION
export LAB_OWNER=$LAB_OWNER
EOF
chmod 600 "$HOME/drillbook-aws/lab-ids.sh"
aws sts get-caller-identity
```

*Path B, lab portal credentials*

```bash
export LAB_OWNER="your-username"
export AWS_REGION="us-east-1"
mkdir -p "$HOME/drillbook-aws"
cat > "$HOME/drillbook-aws/lab-ids.sh" << EOF
export AWS_REGION=$AWS_REGION
export LAB_OWNER=$LAB_OWNER
EOF
chmod 600 "$HOME/drillbook-aws/lab-ids.sh"
aws sts get-caller-identity
```

**Expected output**

```text
{
    "UserId": "...",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-name"
}
```

The account number will be yours. The Arn should name an IAM user or a lab role. It should not contain :root. If it says root, you put the root access key into the CLI. Delete that access key in the console, create an IAM user, and configure the profile again.

> **Note:** Every later AWS drill starts with source "$HOME/drillbook-aws/lab-ids.sh" because a new terminal does not inherit these variables. The file holds ids, not the secret key. The secret stays in ~/.aws/credentials or in the portal's temporary environment.

#### 4. Confirm the region and that EC2 will answer

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws configure get region || echo "region comes from the environment"
aws ec2 describe-instances --region "$AWS_REGION" \
  --query 'Reservations[].Instances[].InstanceId' --output text
echo "describe-instances exited $?"
```

**Expected output**

```text
The region line is the region you chose, or the echo about the environment on path B.
describe-instances prints nothing, or prints instance ids that are already in a shared lab account.
The shell then prints "describe-instances exited 0".
```

> **Warning:** An AccessDenied error means this user cannot call EC2. Stop. Do not attach wider policies in a loop. Ask your instructor. An empty result with exit code 0 means you can list instances and there is nothing to list yet, which is what a fresh personal account should show.

#### Say these out loud

- **What does a successful get-caller-identity prove, and what does it not print?**  
  It proves the CLI can authenticate, and it shows the account and the user or role. It does not print the secret access key. The Arn is the check that you are not the root user.
- **Why do the drills keep naming a region instead of clicking around the console?**  
  EC2 and S3 resources belong to a region. The CLI and the console can quietly point at different ones. One exported region, used in both places, is how you find what you created when it is time to delete it.
- **Why is the owner id in the lab file?**  
  A shared classroom account will contain other students' instances. The owner tag and the owner id in the name are how you recognize yours. In a personal account it still makes the cleanup commands specific.

#### Common mistakes

- Configuring the root access key. The Arn check is there to catch this before you launch anything.
- Setting AWS_PROFILE=drillbook on an Academy lab whose credentials are already in the environment. The profile then shadows the session token.
- Putting the secret key into lab-ids.sh, a screenshot, or this git repository. lab-ids.sh is for region, owner, and later the instance id.
- Continuing after AccessDenied by switching to AdministratorAccess in an account that is not a dedicated sandbox.

**Checkpoint:** get-caller-identity succeeds, the Arn is not root, and describe-instances exits 0 in the region you will use for the rest of the session.

### Drill 2 — Launch a machine and log in

**Time:** 50 min  
**Outcome:** You can launch a t3.micro, connect with a key that stays on your laptop, and stop the instance before you leave it.  
**Hand in:** The SSH session showing the boot file, and describe-instances printing stopped. Do not hand in the .pem file or its contents.

#### 1. Load the lab variables and find today's Amazon Linux AMI

> **Warning:** This drill starts a virtual machine. Finish the stop at the end, and do the cleanup drill before you are done for the day. A stopped instance still stores a disk. Terminate is what deletes it, and that is drill 4. Confirm the hourly price in the console before you launch if you are unsure whether this account's credits or free tier cover a t3.micro.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
AMI=$(aws ssm get-parameter --region "$AWS_REGION" \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query 'Parameter.Value' --output text)
echo "$AMI"
```

**Expected output**

```text
ami- followed by 17 hexadecimal characters. The id changes when Amazon publishes a new image. Yours does not need to match a classmate's.
```

That parameter is a public alias AWS maintains for the current Amazon Linux 2023 image. You do not hard-code an AMI id from a blog post, because those go stale.

#### 2. Create a key pair and a security group that allows SSH from your IP only

The private key is a secret. It will be written to a file in your home directory. Do not commit it, do not email it, and do not paste it into the lab report.

```bash
aws ec2 create-key-pair --region "$AWS_REGION" \
  --key-name "drillbook-$LAB_OWNER" \
  --query 'KeyMaterial' --output text > "$HOME/drillbook-lab.pem.tmp"
head -n 1 "$HOME/drillbook-lab.pem.tmp"
mv "$HOME/drillbook-lab.pem.tmp" "$HOME/drillbook-lab.pem"
chmod 400 "$HOME/drillbook-lab.pem"
```

**Expected output**

```text
The first line of the temp file is -----BEGIN RSA PRIVATE KEY----- or -----BEGIN OPENSSH PRIVATE KEY-----.
```

> **Warning:** If create-key-pair fails, delete the temp file before you retry. An empty redirect target is not a key. If the error says the key name already exists, that name is yours from an earlier attempt only if you created it. aws ec2 delete-key-pair --region "$AWS_REGION" --key-name "drillbook-$LAB_OWNER" removes it. Do not delete a key name you do not recognize.

```bash
MYIP=$(curl -fsS https://checkip.amazonaws.com | tr -d '\n')
echo "$MYIP"
SG=$(aws ec2 create-security-group --region "$AWS_REGION" \
  --group-name "drillbook-$LAB_OWNER" \
  --description "SSH from my current IP only" \
  --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --region "$AWS_REGION" \
  --group-id "$SG" \
  --protocol tcp --port 22 --cidr "$MYIP/32"
echo "$SG"
```

**Expected output**

```text
MYIP is a dotted address, not a range.
The security group id starts with sg-.
The authorize command returns JSON including the rule you added, or it exits 0 on a CLI that prints nothing.
```

The /32 means this one address. 0.0.0.0/0 would mean every address on the internet, and this lab does not use it. If your campus NAT address changes later and SSH starts timing out, add your new address the same way. Do not widen the rule to the world as the first fix.

> **Note:** create-security-group uses the default VPC when you do not pass a VPC id. If the error says there is no default VPC, stop and ask. Do not click through a custom network for this lab.

#### 3. Launch the instance with a one-line boot script

Save this as ~/drillbook-aws/boot.sh. User data runs as root on first boot. This script writes one file so you can prove the boot happened. Do not put a secret in user data. It is retrievable later by anyone who can call the EC2 API for this instance.

**File: `aws/boot.sh`**

```
#!/bin/bash
echo boot-ok > /var/tmp/drillbook.txt
```

```bash
INSTANCE=$(aws ec2 run-instances --region "$AWS_REGION" \
  --image-id "$AMI" \
  --instance-type t3.micro \
  --key-name "drillbook-$LAB_OWNER" \
  --security-group-ids "$SG" \
  --count 1 \
  --user-data "file://$HOME/drillbook-aws/boot.sh" \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=drillbook-$LAB_OWNER},{Key=Project,Value=drillbook},{Key=Owner,Value=$LAB_OWNER}]" \
  --query 'Instances[0].InstanceId' --output text)
echo "$INSTANCE"
cat > "$HOME/drillbook-aws/lab-ids.sh" << EOF
export AWS_REGION=$AWS_REGION
export LAB_OWNER=$LAB_OWNER
export INSTANCE=$INSTANCE
export SG=$SG
EOF
if [ -n "$AWS_PROFILE" ]; then
  printf '%s\n' "export AWS_PROFILE=$AWS_PROFILE" >> "$HOME/drillbook-aws/lab-ids.sh"
fi
chmod 600 "$HOME/drillbook-aws/lab-ids.sh"
```

Path A already has AWS_PROFILE in the environment, so the if keeps it in the file. Path B has no profile, and the if writes nothing. That is what you want.

**Expected output**

```text
The instance id starts with i-.
lab-ids.sh now contains INSTANCE and SG.
```

> **Note:** If the API rejects t3.micro, repeat the run with t2.micro. Both are enough for this lab. If the error says you are not allowed to launch, the sandbox has a limit. Use the type your instructor named. Do not retry in a loop.

#### 4. Wait for a public address and log in

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws ec2 wait instance-running --region "$AWS_REGION" --instance-ids "$INSTANCE"
PUBLIC_IP=$(aws ec2 describe-instances --region "$AWS_REGION" \
  --instance-ids "$INSTANCE" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "$PUBLIC_IP"
ssh -i "$HOME/drillbook-lab.pem" -o StrictHostKeyChecking=accept-new "ec2-user@$PUBLIC_IP"
```

**Expected output**

```text
PUBLIC_IP is a dotted address.
SSH connects. The prompt looks like a shell on an Amazon Linux host.
```

accept-new records the host key on first connection. That is reasonable here because you just created the machine. Do not turn host-key checking off in your SSH config. The username for Amazon Linux 2023 is ec2-user. ubuntu would be the username for an Ubuntu image, and it will fail against this one.

> **Warning:** If PUBLIC_IP prints None, the subnet did not assign a public address. Stop and ask. Do not allocate an Elastic IP. An unattached Elastic IP is a separate charge, and this lab does not need one. If SSH waits and then times out, check that the security group allows port 22 from the IP printed by checkip.amazonaws.com, that the instance state is running, and that the username is ec2-user. A changed campus IP is a common cause. Add the new /32. Do not replace it with 0.0.0.0/0.

On the instance:

```bash
head -n 3 /etc/os-release
cat /var/tmp/drillbook.txt
exit
```

**Expected output**

```text
The os-release lines name Amazon Linux.
cat prints boot-ok.
exit returns you to your laptop.
```

> **Note:** If the file is missing, cloud-init has not finished the user-data script. Wait twenty seconds and cat again. Do not re-launch the instance to hurry it up.

#### 5. Stop the instance

Stop frees the instance from running charges. It does not delete the disk. Drill 4 terminates it. Do this before you close the laptop, even if you plan to come back later today.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws ec2 stop-instances --region "$AWS_REGION" --instance-ids "$INSTANCE"
aws ec2 wait instance-stopped --region "$AWS_REGION" --instance-ids "$INSTANCE"
aws ec2 describe-instances --region "$AWS_REGION" --instance-ids "$INSTANCE" \
  --query 'Reservations[0].Instances[0].State.Name' --output text
```

**Expected output**

```text
stopped
```

The waiter can sit there for a minute or two. That is the command waiting, not a hung terminal. Stopped means you can start the same instance again later. Terminated means it is going away. The cleanup drill is the one that terminates.

#### Say these out loud

- **What is the difference between the image id, the instance id, and the key pair?**  
  The AMI is the template Amazon Linux was built from. The instance id names the virtual machine you launched from it. The key pair is the credential SSH accepts. Deleting the key file on your laptop does not delete the instance. Stopping the instance does not delete the key.
- **Why is the security group a /32 and not 0.0.0.0/0?**  
  Port 22 is the admin login. A /32 allows one address, the one you had when you created the rule. 0.0.0.0/0 allows the whole IPv4 internet to attempt that login. The key is a real secret, and the lab still does not open the port to everyone.
- **What does a stopped instance still cost, and what does terminate change?**  
  Stop ends compute charges for the instance. The root disk usually remains, and storage is billed until the instance is terminated and that disk is deleted. Drill 4 is that step. This lab does not use an Elastic IP.

#### Common mistakes

- SSH as ubuntu or root. This image uses ec2-user.
- A .pem that is group-readable. SSH refuses it. chmod 400 is the fix. If the first line of the file is not a BEGIN line, the create-key-pair command failed and the file is not a key.
- Launching a second instance because the first SSH attempt failed. Look at the security group and the username first. Two forgotten instances are a worse afternoon than one slow login.
- Leaving the instance running because stop and terminate sound similar. Stop now. Terminate in drill 4, after you have the id written down.

**Checkpoint:** You logged in as ec2-user, read boot-ok, exited, and describe-instances prints stopped for the instance id in lab-ids.sh.

### Drill 3 — A private file and a link that expires

**Time:** 40 min  
**Outcome:** You can store an object, keep the bucket closed to the public, and hand out a link that stops working.  
**Hand in:** The 403 from the bare object URL. Say whether the presigned link loaded. Do not paste a presigned URL that is still valid. It contains a signature.

#### 1. Create a bucket with a unique name and block public access

> **Warning:** One small text file is cheap. A bucket left open to the world is the mistake this drill is about. The bare URL at the end of the main steps should return 403. Do not finish while it returns 200.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
BUCKET="drillbook-$ACCOUNT-$(date +%s)"
echo "$BUCKET"
if [ "$AWS_REGION" = "us-east-1" ]; then
  aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION"
else
  aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION" \
    --create-bucket-configuration "LocationConstraint=$AWS_REGION"
fi
aws s3api put-public-access-block --bucket "$BUCKET" --region "$AWS_REGION" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
printf '%s\n' "export BUCKET=$BUCKET" >> "$HOME/drillbook-aws/lab-ids.sh"
```

**Expected output**

```text
create-bucket returns JSON with the bucket name, or a Location field.
put-public-access-block exits 0 and usually prints nothing.
```

Bucket names are global. The account id and the timestamp keep yours from colliding. us-east-1 is the original region and rejects the location constraint that every other region requires. That is what the if is for. New buckets already block public access in current accounts. The command sets the switch explicitly so you can see it.

#### 2. Upload one object and list it with your credentials

Save this as ~/drillbook-aws/hello.txt, or copy student-labs/aws/hello.txt.

**File: `aws/hello.txt`**

```
North Gate Cafe is open.
Today: espresso, cardamom latte, knafeh.
```

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws s3 cp "$HOME/drillbook-aws/hello.txt" "s3://$BUCKET/hello.txt" --region "$AWS_REGION"
aws s3 ls "s3://$BUCKET/" --region "$AWS_REGION"
```

**Expected output**

```text
upload: hello.txt to s3://.../hello.txt
The listing shows hello.txt and a small size.
```

aws s3 ls works because it sends your credentials. That is a different door from a URL someone pastes into a browser.

#### 3. Show that the bare URL is closed, then open a link that expires

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
if [ "$AWS_REGION" = "us-east-1" ]; then
  URL="https://$BUCKET.s3.amazonaws.com/hello.txt"
else
  URL="https://$BUCKET.s3.$AWS_REGION.amazonaws.com/hello.txt"
fi
echo "$URL"
curl -s -o /dev/null -w '%{http_code}\n' "$URL"
aws s3 presign "s3://$BUCKET/hello.txt" --expires-in 120 --region "$AWS_REGION"
```

**Expected output**

```text
curl prints 403.
presign prints one long https URL.
```

Open the presigned URL in a browser now. You should see the two lines of the text file. Wait two minutes and reload it. It should fail. The signature in the query string is what made the first load work, and the expiry is what makes the second load fail. Anyone with that URL can read the object until it expires, so treat a live presigned URL like a short-lived secret. Do not put it in a public channel.

> **Note:** A 403 on the bare URL together with a working presigned URL is the result you want. If the bare URL returns 200, public access is on. Stop and do the lockdown commands in the stretch section before you continue, even if you did not mean to open the bucket.

#### Stretch — Stretch: one public object, then lock it again

Do this only if your instructor assigned it. The point is to make a single object readable, not to make the bucket listable, and to put the lock back before you tick anything off. Skip it if it was not assigned. The main checkpoint already stands.

> **Warning:** The policy below allows s3:GetObject on one key. It does not allow s3:ListBucket, and it does not allow s3:*. A star on the action, or a star on the whole bucket, is not the stretch. It is a different and worse change.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws s3api put-public-access-block --bucket "$BUCKET" --region "$AWS_REGION" \
  --public-access-block-configuration \
  BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false
cat > "$HOME/drillbook-aws/hello-public.json" << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadHelloOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/hello.txt"
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --region "$AWS_REGION" \
  --policy "file://$HOME/drillbook-aws/hello-public.json"
```

Curl the same bare URL as before. This time you want 200, and the body should be the text file. Then put the lock back. Both commands are required.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws s3api delete-bucket-policy --bucket "$BUCKET" --region "$AWS_REGION"
aws s3api put-public-access-block --bucket "$BUCKET" --region "$AWS_REGION" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Curl the bare URL again. It must be 403 before you leave the drill. If you skip the stretch, it should already be 403 from the main steps.

#### Say these out loud

- **Why did the bare URL return 403 while aws s3 ls worked?**  
  The CLI call was signed with your credentials. The bare URL was an anonymous request. Block Public Access, and the absence of a public policy, make the anonymous request fail. Owning the bucket does not make its URLs public.
- **What is in a presigned URL that makes it temporary?**  
  A signature and an expiry, carried in the query string. The signature was made with your credentials. After the expiry, the same URL no longer authorizes the read. It is not a separate copy of the file.
- **Why is Block Public Access a separate switch from a bucket policy?**  
  A bucket policy can say the world may read an object. Block Public Access can stop that grant from taking effect, even if the policy is still stored. You want both the policy gone and the block switched on before you leave.

#### Common mistakes

- Naming the bucket with an underscore, a capital letter, or a space. S3 bucket names are lowercase and hyphenated. The command in the drill already follows that.
- Creating the bucket in a different region from $AWS_REGION, then looking for it in the wrong place in the console. The if statement exists because us-east-1 is the exception.
- Treating a 200 on the bare URL as success. For this lab, 200 on that URL means you still have a public object.
- Pasting a live presigned URL into a shared document. Wait until it has expired, or describe the result in words.

**Checkpoint:** aws s3 ls shows hello.txt, the bare URL returns 403, and the presigned URL loaded before it expired.

### Drill 4 — End with nothing left running

**Time:** 25 min  
**Outcome:** You can list what you created and delete it, and you can show the commands that prove it is gone.  
**Hand in:** The four checks at the end: no instance in a live state, the security group missing, the key pair missing, and the bucket missing. This output is the assignment.

#### 1. Load your ids and look only at your own rows

> **Warning:** This drill is part of the assignment. In a shared account, terminate and delete only the resources whose ids are in your lab-ids.sh, or whose Owner tag is your LAB_OWNER. If a list shows an instance you do not recognize, leave it and ask. Do not write a loop that deletes every name starting with drillbook.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
echo "owner=$LAB_OWNER"
echo "instance=$INSTANCE"
echo "security_group=$SG"
echo "bucket=$BUCKET"
aws ec2 describe-instances --region "$AWS_REGION" \
  --filters "Name=tag:Project,Values=drillbook" "Name=tag:Owner,Values=$LAB_OWNER" \
  --query 'Reservations[].Instances[].{Id:InstanceId,State:State.Name,Type:InstanceType}' \
  --output table
```

**Expected output**

```text
The echoed instance id matches the Id column.
The state is stopped, stopping, or running. If you already terminated it, the state may be terminated or the table may be empty.
```

If INSTANCE is empty because the shell file was lost, copy the Id from the table, the one with your owner tag, and export INSTANCE to that value. If the table has more than one row, stop and look. Do not terminate the list.

#### 2. Terminate the instance and wait until it is gone

Terminate is not stop. After this, the instance does not start again, and the default root volume is deleted with it. The waiter can take a couple of minutes. Leave it.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws ec2 terminate-instances --region "$AWS_REGION" --instance-ids "$INSTANCE"
aws ec2 wait instance-terminated --region "$AWS_REGION" --instance-ids "$INSTANCE"
aws ec2 describe-instances --region "$AWS_REGION" --instance-ids "$INSTANCE" \
  --query 'Reservations[0].Instances[0].State.Name' --output text
```

**Expected output**

```text
terminated
```

> **Note:** If you never launched an instance, skip this step. If terminate says the id does not exist, you are already done with the instance. Write that down and continue with the security group.

#### 3. Delete the security group, the key pair, and the local private key

The security group cannot be deleted while an instance is still using it, including while that instance is shutting-down. That is why the waiter comes first.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws ec2 delete-security-group --region "$AWS_REGION" --group-id "$SG"
aws ec2 delete-key-pair --region "$AWS_REGION" --key-name "drillbook-$LAB_OWNER"
rm -f "$HOME/drillbook-lab.pem" "$HOME/drillbook-lab.pem.tmp"
```

**Expected output**

```text
Both delete commands exit 0.
ls of the pem file fails because the file is gone.
```

Deleting the key pair in AWS does not delete the file on your laptop, and deleting the file does not delete the key pair in AWS. You do both. The private key is no longer useful once the instance is terminated. Do not archive it "in case".

#### 4. Empty the bucket and delete the bucket

S3 will not delete a bucket that still has objects. Empty it, then remove the bucket. --recursive here means every object in this one bucket. It does not mean every bucket in the account. There is no command in this drill that loops over aws s3 ls.

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
aws s3 rm "s3://$BUCKET" --recursive --region "$AWS_REGION"
aws s3 rb "s3://$BUCKET" --region "$AWS_REGION"
```

**Expected output**

```text
delete: s3://.../hello.txt
remove_bucket: s3://...
```

> **Note:** If you skipped the S3 drill, BUCKET is empty and these commands should not be run against a blank name. Skip this step and say so in the hand-in. If the bucket is already gone, the error says it does not exist, and you are done with S3.

#### 5. Prove it, including the things this lab told you not to create

```bash
source "$HOME/drillbook-aws/lab-ids.sh"
echo "--- instances ---"
aws ec2 describe-instances --region "$AWS_REGION" \
  --filters "Name=tag:Owner,Values=$LAB_OWNER" \
    "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'Reservations[].Instances[].InstanceId' --output text
echo "--- security group (NotFound is success) ---"
aws ec2 describe-security-groups --region "$AWS_REGION" --group-ids "$SG"
echo "--- key pair (NotFound is success) ---"
aws ec2 describe-key-pairs --region "$AWS_REGION" --key-names "drillbook-$LAB_OWNER"
echo "--- bucket (NotFound or 404 is success) ---"
aws s3api head-bucket --bucket "$BUCKET" --region "$AWS_REGION"
echo "--- elastic IPs ---"
aws ec2 describe-addresses --region "$AWS_REGION" \
  --query 'Addresses[].PublicIp' --output text
```

**Expected output**

```text
The instance query prints nothing.
The security group command fails with InvalidGroup.NotFound.
The key pair command fails with InvalidKeyPair.NotFound.
head-bucket fails because the bucket does not exist.
describe-addresses prints nothing in a personal account.
```

In a shared account, describe-addresses may list addresses other people allocated. Do not release an address that is not yours. This lab never allocates one, so your own set should be empty. If you allocated one while clicking, release only that allocation id, then ask if you are not sure which one it is.

> **Note:** A NotFound error on the group, the key, and the bucket is the success condition. A quiet empty list is the success condition for instances. Screenshot or paste this output for your instructor. It should contain ids you already know, not a secret key.

#### Say these out loud

- **Why can't you delete the security group first?**  
  The instance's network interface still references it until the instance has terminated. AWS returns a dependency error. The waiter is the reliable order, not a second click.
- **What does a stopped instance still cost that a terminated one does not?**  
  The root volume. Stop released the virtual machine. Terminate, for this Amazon Linux launch, also deletes that volume. Leaving a stopped lab instance until next month is a storage bill and a machine you forgot about.
- **What should you do if the instance table shows a row with no Owner tag that you do not recognize?**  
  Leave it. Ask the instructor. The cleanup commands in this drill take an id you saved, or a row with your owner tag. They are not a sweep of the account.

#### Common mistakes

- Running aws s3 rb on a bucket name you typed from memory and mistyped onto someone else's bucket. Use the BUCKET variable from lab-ids.sh. The head-bucket check is for that same variable.
- Deleting a security group or key pair whose name you did not create. The names in this lab contain your LAB_OWNER.
- Treating stop as the end of the lab. If describe-instances still shows stopped, you are not finished.
- A for-loop over every drillbook resource in a shared account. Do not write one. The class is in that account with you.

**Checkpoint:** No instance with your owner tag is pending, running, stopping, or stopped. The security group, key pair, and bucket each come back NotFound. The .pem file is gone from your home directory.
