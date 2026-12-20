# Redis

## Description

Redis is an in-memory data store commonly used for caching, queues, pub/sub, sessions, and fast temporary state. This stack runs Redis 6.2 on port `6379` and persists snapshots in `./data`.

## Usage

```bash
docker compose -f redis/docker-compose.yml up -d
docker exec -it cache redis-cli ping
```

The expected Redis CLI response is `PONG`.

```bash
docker compose -f redis/docker-compose.yml down
```

## Links

- [Redis documentation](https://redis.io/docs/latest/)
- [Redis Docker Hub](https://hub.docker.com/_/redis)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
