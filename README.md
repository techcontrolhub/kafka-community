# TechControl Hub — Kafka community

Public Kafka dashboard stack. One Compose file starts **local Kafka**, Postgres, APIs, and the UI.

## Run

```bash
git clone https://github.com/techcontrolhub/kafka-community.git
cd kafka-community
docker compose up -d
```

Open **http://127.0.0.1:18777**

- Unlock APIs with `ADMIN_PASSWORD` (default `changeme`).
- Connection **local-kafka** is created automatically (`kafka:9092` inside Docker).
- Host clients can use bootstrap **`localhost:9092`**.

Stop:

```bash
docker compose down
```

## What starts

| Service | Role |
|---------|------|
| `kafka` | Local KRaft broker (Apache Kafka 3.9.1) |
| `kafka-init` | Creates `orders`, `payments`, `audit.events` and sample messages |
| `postgres` | Stores dashboard Kafka connections |
| `kafka-config-manager-service` | Connection API |
| `kafka-manager-service` | Cluster operations API |
| `connection-init` | Registers the `local-kafka` connection |
| `messaging-bff` | UI BFF |
| `kafka-dashboard` | Web UI on port 18777 |

## Images

| Service | Image |
|---------|--------|
| Dashboard UI | `ghcr.io/techcontrolhub/kafka-community/tch-kafka-dashboard:community` |
| Messaging BFF | `ghcr.io/techcontrolhub/kafka-community/messaging-bff:community` |
| Kafka manager | `ghcr.io/techcontrolhub/kafka-community/kafka-manager:community` |
| Kafka config manager | `ghcr.io/techcontrolhub/kafka-community/kafka-config-manager:community` |
| Local Kafka | `apache/kafka:3.9.1` |
| Postgres | `postgres:16-alpine` |

Optional env overrides: copy `.env.example` to `.env`.
