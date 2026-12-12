# Lab 4 — Docker and Compose

[Lab guide](LAB.md)

**Date:** 1 December 2026 · **Environment:** macOS, Docker Desktop, Docker Compose

## Objective

Package the Team Status Board in a Docker image, run it with PostgreSQL using Compose, prove that data survives container replacement, observe a configuration failure and recover from it, and clean up the lab resources.

## Architecture

Browser or curl → Flask/Gunicorn `web` container → PostgreSQL `db` container → named volume `lab4-docker_db-data`. Compose service discovery gives the database the hostname `db`. Without `QUEUE_URL` set, the app writes directly to PostgreSQL.

**Technologies:** Docker, Docker Compose, Python 3.12, Flask, Gunicorn, PostgreSQL 16, curl.

## Implementation

- Completed the Dockerfile: Python slim base image, a separate layer for dependencies, the application copy, port 8000, and a Gunicorn start command.
- Added the `web` service to `docker-compose.yml` with `DB_HOST: db`, the local database settings, and a dependency on the healthy database service.
- Added a web health check that requests `/health` every five seconds.

```bash
docker build -t status-board:local app
docker run -d --rm --name board-alone -p 8001:8000 status-board:local
curl -i http://localhost:8001/health
docker logs board-alone
docker compose up --build -d
docker compose ps
curl -i http://localhost:8000/health
curl -i -X POST http://localhost:8000/messages -H 'Content-Type: application/json' -d '{"text":"Lab 4 is running"}'
curl -i http://localhost:8000/
docker compose restart web
docker compose down && docker compose up -d
```

For the failure test I set a wrong `DB_PASSWORD` on the web service only, ran `docker compose up -d`, checked `/health`, then restored the correct value.

## Results

| Check | Result | Evidence |
|---|---|---|
| Image build | Succeeded in 11.4 s; the pip layer took 8.2 s. | `01-build.png` |
| Layer cache | An unchanged rebuild took 0.2 s. After an app source change, only the app `COPY` layer re-ran; dependency installation stayed cached. | `02-cached-build.png`, `02-source-change.png` |
| Standalone container | The process ran, but `/health` returned HTTP 503 `database not reachable` because no database was running. Logs showed connection refused on `localhost:5432`. | `03-user-standalone-container.png` |
| Compose | Database healthy and web running; `/health` returned HTTP 200 with `mode: direct` and `status: ok`. | `04-user-compose-health.png`, `04-user-compose-config.png` |
| Save and read | POST returned HTTP 201 `saved`; `GET /` returned HTTP 200 and showed “Lab 4 is running” in curl and in the browser. | `05-user-message-post-and-get.png`, `05-user-message-browser.png` |
| Persistence | The message survived a web restart and a full `down` / `up -d`. | `06-user-volume-persistence.png` |
| Wrong password and recovery | The wrong web password produced HTTP 503; restoring it produced HTTP 200, and the message was still there. | `07-user-wrong-db-password.png`, `07-user-db-password-recovery.png` |
| Health check | `docker compose ps` showed both services `healthy`; `/health` returned HTTP 200. | `08-user-web-healthcheck.png` |
| Cleanup | Compose containers and network removed, `board-alone` absent, named volume removed. | `09-user-cleanup-volume-retained.png`, `10-user-full-cleanup.png` |

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| The first build failed with Docker Hub HTTP 401. | My Docker Hub personal access token had expired. Once Docker was authenticated again, the next build succeeded. (`01-auth-error.png`) |
| `/health` returned 503 from the standalone container. | Expected: the container had no database next to it. |
| `/health` returned 503 after the password change. | A healthy PostgreSQL container does not mean the app can authenticate. Restoring the password recovered the service without losing data. |

## Security considerations

- The Compose password was a disposable local value, not a real secret. Real passwords belong outside committed files.
- Only the web service published a host port (8000); the database had none.
- Cleanup targeted this lab's containers, network, and volume only. I did not run a global `docker system prune`.

## Lessons learned

- A running container and a healthy application are different things; a health endpoint should check the dependency the app needs.
- Compose service names are network addresses.
- A named volume keeps data across container replacement, and deleting the volume deletes the data.
- Putting dependencies in their own layer makes source-only rebuilds fast.

## Cleanup

`docker compose down` removed the containers and network. After confirming I no longer needed the data, I removed `lab4-docker_db-data`; a filtered `docker volume ls` returned nothing. Images were kept for Lab 5.

## Conclusion

The app ran locally with PostgreSQL, kept its data across container replacement, reported its own health, and recovered from a bad credential. The next step is building and publishing the image in CI.
