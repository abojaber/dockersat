# ELK and Kafka Stack

## Description

This stack combines Elasticsearch and Kibana with Apache Kafka, ZooKeeper, Schema Registry, Kafka Connect, and Confluent Control Center for local search, analytics, event streaming, and integration testing.

Elasticsearch exposes port `9200`, Kibana `5601`, Kafka `9092`, Schema Registry `8081`, Kafka Connect `8083`, and Confluent Control Center `9021`.

## Usage

Review and set the required environment values before starting the stack. An example or reference password file may be needed by the setup service:

```bash
docker compose -f elk/docker-compose.yml up -d --build
```

Open:

- Kibana: `http://localhost:5601`
- Kafka Control Center: `http://localhost:9021`
- Elasticsearch: `http://localhost:9200`

```bash
docker compose -f elk/docker-compose.yml down
```

## Links

- [Elastic Stack documentation](https://www.elastic.co/guide/index.html)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Confluent Platform documentation](https://docs.confluent.io/)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
