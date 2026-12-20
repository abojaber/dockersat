# Metabase

## Description

Metabase is a business intelligence and analytics application for querying databases and building dashboards. This stack runs Metabase with a dedicated PostgreSQL application database and reads database credentials from local secret files.

## Usage

Review `db_user.txt` and `db_password.txt`, then start the stack:

```bash
docker compose -f metabase/docker-compose.yml up -d
```

Open `http://localhost:3000`.

```bash
docker compose -f metabase/docker-compose.yml logs -f
docker compose -f metabase/docker-compose.yml down
```

## Links

- [Metabase documentation](https://www.metabase.com/docs/latest/)
- [Metabase Docker documentation](https://www.metabase.com/docs/latest/installation-and-operation/running-metabase-on-docker)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
