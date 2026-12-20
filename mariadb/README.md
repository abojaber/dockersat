# MariaDB

## Description

MariaDB is a community-developed relational database compatible with MySQL. This stack persists database files in `./data` and exposes MariaDB on host port `3306`.

## Usage

Copy the environment example and set the database credentials:

```bash
cp mariadb/.env.example mariadb/.env
docker compose -f mariadb/docker-compose.yml up -d
```

Connect with a compatible client:

```text
Host: localhost
Port: 3306
```

```bash
docker compose -f mariadb/docker-compose.yml down
```

Use `docker compose -f mariadb/docker-compose.yml down -v` only when you want to delete the persisted database.

## Links

- [MariaDB documentation](https://mariadb.com/docs/)
- [MariaDB Docker Hub](https://hub.docker.com/_/mariadb)
- [Environment example](.env.example)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
