# Jupyter Notebook

## Description

This folder provides a Python/Jupyter development environment for notebooks and scripts. The container builds a local image from `Dockerfile`, exposes Jupyter on host port `8081`, and mounts `./code` into `/code`.

The Python dependencies are defined in `requirements.txt`.

## Usage

```bash
docker compose -f jupyter-notebook/docker-compose.yml up --build
```

Open `http://localhost:8081`.

```bash
docker compose -f jupyter-notebook/docker-compose.yml down
```

## Links

- [Jupyter documentation](https://docs.jupyter.org/)
- [Python Docker images](https://hub.docker.com/_/python)
- [Compose file](docker-compose.yml)
- [Dockerfile](Dockerfile)
- [Repository root](../README.md)
