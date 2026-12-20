# Microsoft SQL Server

## Description

Microsoft SQL Server is a relational database platform for transactional applications and analytics. This stack builds a local SQL Server container, exposes port `1433` as host port `1443`, and mounts data, logs, and migration scripts.

## Usage

Copy the environment example and set `MSSQL_SA_PASSWORD`:

```bash
cp mssql/.env.example mssql/.env
docker compose -f mssql/docker-compose.yml up -d --build
```

Connect to:

```text
Host: localhost
Port: 1443
User: sa
```

```bash
docker compose -f mssql/docker-compose.yml logs -f
docker compose -f mssql/docker-compose.yml down
```

## Links

- [SQL Server documentation](https://learn.microsoft.com/sql/)
- [SQL Server Linux containers](https://learn.microsoft.com/sql/linux/sql-server-linux-docker-container-deployment)
- [Environment example](.env.example)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
