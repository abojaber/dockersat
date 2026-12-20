# Neo4j

## Description

Neo4j is a graph database that stores data as nodes and relationships and provides Cypher query support. This stack exposes the HTTP Browser interface on port `7474` and the Bolt protocol on port `7687`, with configuration and data persisted locally.

## Usage

Copy the environment example and configure the image and authentication values:

```bash
cp neo4j/.env.example neo4j/.env
docker compose -f neo4j/docker-compose.yml up -d
```

Open `http://localhost:7474`.

```bash
docker compose -f neo4j/docker-compose.yml logs -f
docker compose -f neo4j/docker-compose.yml down
```

## Links

- [Neo4j documentation](https://neo4j.com/docs/)
- [Neo4j Docker documentation](https://neo4j.com/docs/operations-manual/current/docker/)
- [Environment example](.env.example)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
