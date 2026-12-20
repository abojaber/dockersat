# midPoint

## Description

midPoint is an identity governance and administration platform for provisioning, synchronization, identity lifecycle, and access management. This stack runs the midPoint server with PostgreSQL and pins the midPoint image version to avoid unintended repository migrations.

The server joins the external `mp_integration_net` network, allowing it to communicate with FreeIPA or other integration containers.

## Usage

```bash
docker network create mp_integration_net
docker compose -f midpoint/docker-compose.yml up -d
```

Open `http://localhost:8080`. Review `.env` and the Compose file before deployment because development credentials are included for local testing.

```bash
docker compose -f midpoint/docker-compose.yml logs -f
docker compose -f midpoint/docker-compose.yml down
```

## Links

- [midPoint documentation](https://docs.evolveum.com/)
- [midPoint Docker deployment](https://docs.evolveum.com/midpoint/deployment/container/)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
