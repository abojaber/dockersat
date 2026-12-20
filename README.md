# dockersat

Docker-based environments for quickly testing applications and infrastructure locally.

> These configurations are intended for development and testing only. They are not production-hardened.

## Prerequisites

- Docker
- Docker Compose
- Optional: Git Bash or a Linux/macOS shell

Verify the installation:

```bash
docker --version
docker compose version
```

## Available environments

| Directory | Application | Start command |
|---|---|---|
| `python_script/` | Python application | `docker compose -f python_script/docker-compose.yml up -d` |
| `mssql/` | Microsoft SQL Server | `docker compose -f mssql/docker-compose.yml up -d` |
| `mariadb/` | MariaDB | `docker compose -f mariadb/docker-compose.yml up -d` |
| `redis/` | Redis/KeyDB | `docker compose -f redis/docker-compose.yml up -d` |
| `neo4j/` | Neo4j | `docker compose -f neo4j/docker-compose.yml up -d` |
| `metabase/` | Metabase | `docker compose -f metabase/docker-compose.yml up -d` |
| `elk/` | Elasticsearch, Kibana, Kafka, Logstash | `docker compose -f elk/docker-compose.yml up -d` |
| `jupyter-notebook/` | Jupyter Notebook | `docker compose -f jupyter-notebook/docker-compose.yml up -d` |
| `network/` | Squid proxy | `docker compose -f network/squid_proxy/docker-compose.yml up -d` |
| `nocoDB/` | NocoDB | `docker compose -f nocoDB/docker-compose.yml up -d` |
| `dataiku/` | Dataiku | `docker compose -f dataiku/docker-compose.yml up -d` |
| `midpoint/` | midPoint and PostgreSQL | See [midPoint](#midpoint) |
| `dotnet/` | .NET console application | `docker build -t dockersat-dotnet dotnet && docker run --rm -it dockersat-dotnet` |
| `freeIPA/` | FreeIPA identity server | `docker compose -f freeIPA/docker-compose.yml up -d` |
| `samba/` | Samba Active Directory Domain Controller | `docker compose -f samba/docker-compose.yml up -d` |
| `logstash/` | Logstash event processing | `docker compose -f logstash/docker-compose.yml up -d` |
| `postgresql/` | PostgreSQL database example | `docker build -f postgresql/dockerfile -t dockersat-postgres postgresql` |

## General usage

Start an environment:

```bash
docker compose -f <directory>/docker-compose.yml up -d
```

Display running containers:

```bash
docker compose -f <directory>/docker-compose.yml ps
```

View logs:

```bash
docker compose -f <directory>/docker-compose.yml logs -f
```

Stop and remove containers:

```bash
docker compose -f <directory>/docker-compose.yml down
```

Remove containers and volumes for a clean reset:

```bash
docker compose -f <directory>/docker-compose.yml down -v
```

> `down -v` deletes persistent test data stored in Docker volumes.

## Environment variables

Several environments include a `.env.example` file. Copy it before starting the stack:

```bash
cp mssql/.env.example mssql/.env
cp neo4j/.env.example neo4j/.env
```

Review environment variables before deployment and never commit real passwords or production credentials.

## midPoint

Create the shared integration network and start midPoint:

```bash
docker network inspect mp_integration_net >/dev/null 2>&1 ||
  docker network create mp_integration_net
docker compose -f midpoint/docker-compose.yml up -d
```

MidPoint is available at:

```text
http://localhost:8080
```

Before starting, replace the example credentials in [`midpoint/.env`](midpoint/.env). The file documents the required bind and administrator passwords.

## RabbitMQ quick test

```bash
docker run --rm -it \
  -p 15672:15672 \
  -p 5672:5672 \
  rabbitmq:3-management
```

Open `http://localhost:15672`. The default credentials are `guest` / `guest`.
