# voting-stack-observability

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Oussama_Boukhachem-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/oussama-boukhachem/)

A multi-container voting app with a monitoring stack running next to it: Prometheus, Grafana, Loki, Promtail, cAdvisor and node-exporter.

The app itself is Docker's [example-voting-app](https://github.com/dockersamples/example-voting-app) — a Flask frontend, a Node.js results page and a .NET worker that moves votes from Redis into PostgreSQL. I kept the app code as it was and changed what was needed to run it properly: credentials come from env vars, containers run as non-root, and everything is wired into a local-only compose stack.

**Stack:** Docker · Docker Compose · Grafana · Prometheus · Loki · Promtail · cAdvisor · node-exporter · PostgreSQL · Redis · Python (Flask) · Node.js · .NET

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=grafana&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)

![Grafana overview dashboard](assets/screenshots/grafana-overview.png)

## Stack

| Service | Role | Host port |
|---|---|---|
| vote | Flask voting page | 127.0.0.1:8080 |
| result | Node.js results page (Socket.IO) | 127.0.0.1:8081 |
| worker | .NET vote consumer (Redis to Postgres) | - |
| redis | Vote queue, no persistence | - |
| db | PostgreSQL 15 | - |
| prometheus | Metrics, 7 day retention | 127.0.0.1:9090 |
| grafana | Dashboards, datasources provisioned | 127.0.0.1:3000 |
| loki | Log store | 127.0.0.1:3100 |
| promtail | Ships Docker container logs to Loki | - |
| cadvisor | Container CPU / memory / network metrics | - |
| node-exporter | Host CPU / memory / disk / network metrics | - |

## How it fits together

Three Docker networks:

- `front-tier` — the two web apps. Only these two publish ports, both on `127.0.0.1`.
- `back-tier` — `internal: true`, so Docker adds no gateway route. `db` and `redis` live here and have no host ports at all. Only containers on this network can reach them.
- `monitoring` — Prometheus, Grafana, Loki, Promtail, cAdvisor and node-exporter. None of the app containers are on it.

A vote goes: `vote` pushes it to the Redis list `votes` → `worker` pops it and inserts/updates it in Postgres → `result` polls the table every second and pushes the counts over Socket.IO.

<img src="assets/screenshots/architecture.jpg" alt="Hand-drawn architecture diagram" width="700">

Prometheus scrapes cAdvisor, node-exporter, Loki and itself every 15s. Promtail reads container stdout/stderr through the Docker socket and log directory (both mounted read-only) and pushes to Loki. Grafana has both datasources provisioned, so there is nothing to set up manually.

## Run it

```bash
cp .env.example .env
# set POSTGRES_PASSWORD and GRAFANA_PASSWORD in .env
docker compose up -d --build
docker compose ps
```

Then open:

- Voting app — http://127.0.0.1:8080
- Results — http://127.0.0.1:8081
- Grafana — http://127.0.0.1:3000 (login from `.env`)
- Prometheus — http://127.0.0.1:9090

Stop with `docker compose down` (add `-v` to also remove the volumes).

## Dashboards

All three are provisioned from JSON in `monitoring/grafana/dashboards/`, under the **Voting Stack** folder:

- **Overview** — `/d/voting-stack/overview`: stat cards, a container table, CPU/memory/network per container, host summaries and a live log panel. Container names in the table and chart legends open the container dashboard.
- **Container** — `/d/voting-stack-container/container`: pick a container, get its CPU, memory, network, filesystem I/O, log rate and logs.
- **Host** — `/d/voting-stack-host/host`: host CPU by mode, memory, load, filesystems, disk I/O, network, scrape target health and service logs.

## Security

- Every published port is bound to `127.0.0.1`, nothing listens on the LAN interface.
- `db` and `redis` are on the internal `back-tier` and publish no ports.
- Passwords live in `.env` (mode 600, git-ignored); compose refuses to start if a password variable is missing.
- App containers run as unprivileged users (uid 10001 / node) with `no-new-privileges`.
- Removed the upstream dev setup: no source bind mounts, no nodemon, no debug port.
- cAdvisor is privileged because it needs host cgroup access, but it has no published port and sits only on the monitoring network.

## Screenshots

| | |
|---|---|
| ![Vote page](assets/screenshots/frontend-vote.png) | ![Results page](assets/screenshots/frontend-results.png) |
| ![Grafana dashboards](assets/screenshots/grafana-dashboards.png) | ![Containers dashboard](assets/screenshots/grafana-containers.png) |
| ![Containers dashboard logs](assets/screenshots/grafana-containers-logs.png) | ![Host dashboard](assets/screenshots/grafana-host.png) |
| ![Host dashboard logs](assets/screenshots/grafana-host-logs.png) | ![docker compose ps](assets/screenshots/terminal-docker-ps.png) |

## Postgres demo (30s)

Quick screen recording of the database container: connecting with `psql`, checking the `votes` table and querying the counts.

![Postgres demo](assets/video/postgres-demo.gif)

[Watch the full quality MP4](assets/video/postgres-demo.mp4)

## Layout

```
docker-compose.yml           app + monitoring stack
.env.example                 template for secrets
vote/ result/ worker/        app source
monitoring/prometheus/       scrape config
monitoring/loki/             Loki config
monitoring/promtail/         Docker log shipping config
monitoring/grafana/          datasource, dashboard and provider configs
assets/                      screenshots and demo video
```

## Notes

- Docker Compose v2 required (tested with Compose v5.6 / Docker 29).
- cAdvisor is pinned to v0.55.1; older versions fail against Docker Engine 29 because their Docker API client is too old and container names go missing.
- App images are built locally from the Dockerfiles in `vote/`, `result/` and `worker/`.
- Upstream app license: MIT (see `LICENSE`).
