# NocoDB

## Description

NocoDB is an open-source, spreadsheet-style interface for relational databases. It allows teams to create API-backed tables, views, forms, and integrations without building a custom administration UI.

This stack runs NocoDB on host port `8080` and stores application data in `./nocodb`.

## Usage

```bash
docker compose -f nocoDB/docker-compose.yml up -d
```

Open `http://localhost:8080`.

```bash
docker compose -f nocoDB/docker-compose.yml logs -f
docker compose -f nocoDB/docker-compose.yml down
```

## Links

- [NocoDB documentation](https://docs.nocodb.com/)
- [NocoDB Docker deployment](https://docs.nocodb.com/getting-started/self-hosted/installation/)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
