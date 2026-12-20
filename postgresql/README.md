# PostgreSQL

## Description

PostgreSQL is an open-source relational database known for reliability, extensibility, and SQL support. This folder contains a custom Dockerfile and `init.sql` script that create an example database, user, table, and seed rows.

The default development credentials are defined in `dockerfile` and `init.sql`; change them before use outside a local trusted environment.

## Usage

Build and run the example image:

```bash
docker build -f postgresql/dockerfile -t dockersat-postgres postgresql
docker run --rm --name dockersat-postgres -p 5432:5432 dockersat-postgres
```

Connect with:

```text
Host: localhost
Port: 5432
Database: mydatabase
```

Stop and remove the container:

```bash
docker rm -f dockersat-postgres
```

## Links

- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [PostgreSQL Docker Hub](https://hub.docker.com/_/postgres)
- [Dockerfile](dockerfile)
- [Initialization script](init.sql)
- [Repository root](../README.md)
