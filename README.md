# TechControl Hub — Kafka community

Public Kafka dashboard stack. Pull images from GHCR and run with one Compose file. No source checkout required.

## Run

```bash
git clone https://github.com/techcontrolhub/kafka-community.git
cd kafka-community
docker compose up -d
```

Or download only `docker-compose.yml` and run it.

Open **http://127.0.0.1:18777**

1. Unlock APIs with `ADMIN_PASSWORD` (default `changeme`).
2. Add a connection with bootstrap servers **`kafka:9092`** (the demo broker in this stack).

Stop:

```bash
docker compose down
```

## Images

These packages are published from this public repo. Anyone can pull them without `docker login`.

| Service | Image |
|---------|--------|
| Dashboard UI | `ghcr.io/techcontrolhub/kafka-community/tch-kafka-dashboard:community` |
| Messaging BFF | `ghcr.io/techcontrolhub/kafka-community/messaging-bff:community` |
| Kafka manager | `ghcr.io/techcontrolhub/kafka-community/kafka-manager:community` |
| Kafka config manager | `ghcr.io/techcontrolhub/kafka-community/kafka-config-manager:community` |
| Demo broker | `apache/kafka:3.9.1` |
| Postgres | `postgres:16-alpine` |

Optional env overrides: copy `.env.example` to `.env`.
