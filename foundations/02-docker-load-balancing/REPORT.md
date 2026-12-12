# Lab 2 — Docker load balancing with Traefik and MariaDB

[Lab guide](LAB.md)

**Date:** 17 November 2026 · **Environment:** macOS (Apple Silicon), Docker Desktop, Docker Compose, Docker Swarm

## Objective

Run a Python/Flask web app behind Traefik with a MariaDB database, scale the web tier up and down with Docker Compose, check how requests are distributed, and try the same stack on Docker Swarm.

## Architecture

| Component | Role | Configuration |
|---|---|---|
| Traefik | Reverse proxy and service discovery | Host port 8888 → HTTP 80; dashboard on 8889 |
| Flask `web` | Handles the form, the calculation, and database writes | Internal port 5000; horizontally scalable |
| MariaDB | Stores session metadata and results | MariaDB 10.6; data in `./db-data` |
| Docker Compose | Local lifecycle, scaling, and logs | `web` scaled 3 → 4 → 2 |
| Docker Swarm | Single-node orchestration | Stack `webapp`; 3 web replicas |

Request path: client (`localhost:8888`) → Traefik → an available Flask replica → MariaDB for form submissions.

## Implementation and results

### Docker Compose

```bash
docker compose up -d --build --scale web=3
docker compose logs --tail=40 web
docker compose up -d --scale web=4
for i in {1..100}; do curl -fsS http://localhost:8888/ > /dev/null; done
docker compose up -d --scale web=2
for i in {1..40}; do curl -fsS http://localhost:8888/ > /dev/null; done
```

| Test | Result |
|---|---|
| Start with 3 replicas | Database initialised; GET and POST requests returned HTTP 200 and were served by different replicas. |
| Scale up to 4 | `web-1` to `web-4` running beside MariaDB and Traefik. |
| 100 requests across 4 replicas | 25 / 25 / 25 / 25 |
| Scale down to 2 | `web-3` and `web-4` removed; `web-1` and `web-2` still running. |
| 40 requests across 2 replicas | 20 / 20, with no failed requests. |

### Docker Swarm

```bash
docker swarm init
docker stack deploy -c docker-compose.yml webapp
docker service scale webapp_web=3
docker compose stop
docker service update --force webapp_db
docker service ls
```

| Service | Final replicas |
|---|---|
| `webapp_web` | 3/3 |
| `webapp_traefik` | 1/1 |
| `webapp_db` | 1/1 — logs show `ready for connections` |

## Errors and troubleshooting

| Problem | Cause and resolution |
|---|---|
| `webapp_db` stayed at 0/1 on Swarm; its logs showed lock errors on `aria_log_control` and `ibdata1` (error 11). | The Compose MariaDB was still running and using the same `./db-data` folder. Stopping Compose and forcing a Swarm DB update fixed it. |
| `utm_source` query parameter in the Flask logs. | It came from opening a tracked link; clean direct requests were used for the tests. |
| Compose warned that the top-level `version` field is obsolete. | Non-blocking; current Compose ignores it. |
| `docker stack deploy` ignores `build:`. | Swarm used the already built `my-python-app` image. |
| The Swarm worker join token was visible in a terminal screenshot. | Redacted in the report; the token should be rotated after sharing. |

## Security considerations

- The Flask development server, the insecure Traefik dashboard, and the mounted Docker socket are lab conveniences only. A real deployment needs a production WSGI server, a protected dashboard, and no unnecessary socket mount.
- Sample database passwords belong in Docker secrets or a secret manager, not in the Compose file.
- Join tokens are credentials and must not be shared in screenshots.

## Limitations

- The Compose file is written for Compose (`build:`, `--providers.docker`, top-level labels). On Swarm, Traefik needs the Swarm provider and service-level `deploy` labels, and no successful HTTP response through the Swarm route was captured.
- No SQL query was captured to confirm saved rows after scaling.

## Lessons learned

- Scaling a stateless web tier is one command; Traefik discovers the new replicas automatically.
- Two database processes must never share one data directory.
- The same file does not automatically behave the same on Compose and on Swarm.

## Cleanup

The Swarm stack can be removed with `docker stack rm webapp` and Swarm left with `docker swarm leave --force`. `./db-data` is kept unless the data is no longer needed.

## Conclusion

Compose scaling and Traefik load balancing worked and were measured: an even 25/25/25/25 split with four replicas and 20/20 after scaling down. On Swarm the services recovered to full strength; Swarm routing is the remaining check.
