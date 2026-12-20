# Python Script

## Description

This folder provides a Dockerized Python application environment. Source files are mounted from `./code` into `/code`, allowing local Python changes to be tested in a container without rebuilding for every edit.

The included example reads and transforms YAML files.

## Usage

```bash
docker compose -f python_script/docker-compose.yml up --build
```

The configured host port is `5050`, forwarding to port `5000` in the container.

```bash
docker compose -f python_script/docker-compose.yml down
```

## Links

- [Python documentation](https://docs.python.org/)
- [Docker Python images](https://hub.docker.com/_/python)
- [Compose file](docker-compose.yml)
- [Dockerfile](Dockerfile)
- [Repository root](../README.md)
