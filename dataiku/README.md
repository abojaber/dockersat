# Dataiku DSS

## Description

Dataiku DSS is a collaborative data science and machine learning platform for preparing data, building visual data pipelines, and training and deploying models. This stack runs DSS 14.2.0 on port `10000` and stores DSS data in `./data`.

The included configuration creates a development administrator account. Change the default credentials before exposing the stack beyond a trusted local environment.

## Usage

```bash
docker compose -f dataiku/docker-compose.yml up -d
```

Open `http://localhost:10000` and sign in with `admin` / `admin` unless the credentials were changed.

```bash
docker compose -f dataiku/docker-compose.yml logs -f
docker compose -f dataiku/docker-compose.yml down
```

## Links

- [Dataiku DSS documentation](https://doc.dataiku.com/)
- [Dataiku Docker image](https://hub.docker.com/r/dataiku/dss)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
