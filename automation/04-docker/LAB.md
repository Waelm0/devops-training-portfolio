# Lab 4 — Dockerize the Team Status Board

About 45 minutes. You will put a small web app into a Docker image, then run it together with a Postgres database using Docker Compose.

Labs 4 to 11 tell one story. Your team lead wants the **Team Status Board** online: a web page where people post short status messages, and the page lists the latest ones. Over the next labs you will build the image in CI, create a server and a queue on AWS, configure the server with Ansible, and deploy the app with one button. Lab 12 removes everything. This lab is the first step: make the app run in a container on your own machine.

A Docker **image** is a packaged copy of the app and everything it needs to run. A **container** is a running copy of an image. Compose starts several containers together and puts them on one network.

## What is in this folder

| Path | Role |
|---|---|
| `app/app.py` | The web app (Flask). `/` lists messages, `POST /messages` adds one, `/health` says whether the app can reach its database |
| `app/db.py` | Talks to Postgres |
| `app/sqs.py`, `app/worker.py` | Used from Lab 7. They read messages from an AWS queue. Ignore them for now |
| `app/requirements.txt` | The Python packages the app needs |
| `app/Dockerfile` | The recipe for the image. **You finish it** |
| `app/test_app.py` | Small tests. Lab 5 runs them in GitHub |
| `docker-compose.yml` | Starts the database and the web container. **You add the web part** |

You do not write any Python in these labs. The app takes all of its settings from environment variables (`DB_HOST`, `DB_PASSWORD`, and so on). That is how the same image will run on your laptop now and on a server later.

## Before you start

- Run these commands in WSL, from the repository root.
- Docker is running (`docker info` prints server information).

```bash
cd lab4-docker
```

## 1. Finish the Dockerfile

Open `app/Dockerfile`. It has three `TODO` comments. Replace them so the file looks like this:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

What each line does:

| Line | Meaning |
|---|---|
| `FROM python:3.12-slim` | Start from an image that already has Python |
| `WORKDIR /app` | Work in `/app` inside the image |
| `COPY requirements.txt .` and `RUN pip install ...` | Install the packages |
| `COPY . .` | Copy the app code |
| `EXPOSE 8000` | Documentation: the app listens on port 8000 |
| `CMD [...]` | The command the container runs when it starts. `app:app` means "the object `app` in `app.py`" |

The requirements are copied and installed **before** the rest of the code. Docker builds an image in layers and reuses a layer when its input has not changed. A change to `app.py` then does not make Docker install the packages again. Try it in step 2.

## 2. Build and run the image alone

```bash
docker build -t status-board:local app
```

The first build downloads Python and the packages. Run the same command again: every step says `CACHED`. Now add a blank line at the end of `app/app.py` and build once more. Only the `COPY . .` step and the ones after it run again; the `pip install` step stays cached.

Run the container:

```bash
docker run -d --rm --name board-alone -p 8001:8000 status-board:local
curl -i localhost:8001/health
```

You should get `503` and `database not reachable`. That is correct: there is no database yet, and `/health` checks it. A health check that says "ok" while the app cannot do its job is worse than none. Later labs use this endpoint to decide whether a deploy worked.

```bash
docker logs board-alone
docker rm -f board-alone
```

## 3. Add the web service to Compose

Open `docker-compose.yml`. The `db` service is already there. Replace the `TODO` comment with:

```yaml
  web:
    build: ./app
    ports:
      - "8000:8000"
    environment:
      DB_HOST: db
      DB_NAME: board
      DB_USER: board
      DB_PASSWORD: board-password
    depends_on:
      db:
        condition: service_healthy
```

Keep two spaces of indentation, so `web:` lines up with `db:`.

| Setting | Meaning |
|---|---|
| `build: ./app` | Build the image from the Dockerfile you just wrote |
| `ports` | Host port 8000 goes to container port 8000 |
| `environment` | The settings the app reads. `DB_HOST: db` works because Compose gives every service a DNS name equal to its service name |
| `depends_on ... service_healthy` | Start `web` only after Postgres answers `pg_isready` |

The password here is a throwaway for your laptop. Real passwords never go in a file that is committed. You will see how to handle that in Labs 8 and 10.

## 4. Run the whole stack

```bash
docker compose up --build -d
docker compose ps
curl localhost:8000/health
```

`/health` now returns `{"mode":"direct","status":"ok"}`. **Direct mode** means the app writes messages straight into the database. In Lab 7 you will add a queue, and the mode becomes `queue`.

Post a message and read it back:

```bash
curl -X POST localhost:8000/messages -H "Content-Type: application/json" -d '{"text":"Lab 4 is running"}'
curl localhost:8000/
```

Open http://localhost:8000 in a browser. Your message is in the list.

## 5. See where the data lives

The database files are in a **volume** named `db-data`. A volume is storage that belongs to Docker, not to one container.

```bash
docker compose restart web
curl localhost:8000/
```

The message is still there. Now remove the containers but keep the volume, and start again:

```bash
docker compose down
docker compose up -d
curl localhost:8000/
```

The message is still there, because `down` leaves volumes alone. Finally:

```bash
docker compose down -v
```

`-v` removes the volume too, so the next `up` starts with an empty database.

## 6. Look at the settings from inside

```bash
docker compose up -d
docker compose exec web env | grep DB_
```

These are the values from the `environment:` block. Change `DB_PASSWORD` for `web` only, run `docker compose up -d`, and open http://localhost:8000/health. It returns `503`, because Postgres rejects the password. Put the correct value back and run `docker compose up -d` again.

## 7. Clean up

```bash
docker compose down -v
```

## Done when

- `docker build` finishes and a second build reports `CACHED` for every step.
- `curl localhost:8000/health` returns `"status":"ok"` with Compose running.
- A message you post is still listed after `docker compose restart web`.
- After `docker compose down -v`, no `lab4-docker` containers or volumes remain (`docker compose ps -a` is empty, `docker volume ls` has no `lab4-docker_db-data`).

## If you finish early

Add this to the `web` service, run `docker compose up -d`, and watch `docker compose ps` show `healthy` after a few seconds:

```yaml
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 5s
      timeout: 3s
      retries: 5
```

## If something fails

| What you see | What to do |
|---|---|
| `port is already allocated` on 8000 or 8001 | Another program uses that port. Change the left number in `ports:` (for example `"8010:8000"`) and use that port in the `curl` commands |
| `docker compose` says `service "web" has neither an image nor a build context` | The `web:` block is indented wrongly. It must line up with `db:` |
| `/health` stays `503` after step 4 | Run `docker compose logs web`. A wrong `DB_*` value shows up as a Postgres error. Compare the block with step 3 |
| The build fails with `$'\r'` or `exec format error` | Save the file with Unix line endings (LF) and build again |
| `Cannot connect to the Docker daemon` | Start Docker Desktop, then run `docker info` |
