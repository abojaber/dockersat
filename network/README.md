# Squid Proxy

## Description

This folder provides a Squid transparent proxy container for local network and HTTPS proxy testing. It exposes proxy ports `3128`-`3131` and persists Squid logs and cache data on the host.

## Usage

```bash
docker compose -f network/squid_proxy/docker-compose.yml up -d
```

Configure the client or application proxy endpoint as:

```text
Host: localhost
Port: 3128
```

```bash
docker compose -f network/squid_proxy/docker-compose.yml logs -f
docker compose -f network/squid_proxy/docker-compose.yml down
```

## Links

- [Squid documentation](https://wiki.squid-cache.org/)
- [Squid proxy project](https://www.squid-cache.org/)
- [Compose file](squid_proxy/docker-compose.yml)
- [Repository root](../README.md)
