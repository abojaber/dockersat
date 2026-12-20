# Logstash

## Description

Logstash is a data processing pipeline that collects, transforms, and forwards events to destinations such as Elasticsearch. This stack builds a local Logstash image and exposes common Lumberjack, Beats, monitoring, and TCP/UDP ports.

## Usage

Copy and configure the environment example if needed:

```bash
cp logstash/.env.example logstash/.env
docker compose -f logstash/docker-compose.yml up -d --build
```

Useful ports:

- `5044`: Beats input
- `9600`: Logstash monitoring API
- `50000`: TCP and UDP input

```bash
docker compose -f logstash/docker-compose.yml logs -f
docker compose -f logstash/docker-compose.yml down
```

## Links

- [Logstash documentation](https://www.elastic.co/guide/en/logstash/current/index.html)
- [Environment example](.env.example)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
