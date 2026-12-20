# FreeIPA

## Description

This folder provides a containerized FreeIPA server for local development and integration testing. The stack uses the AlmaLinux FreeIPA image and exposes DNS, Kerberos, LDAP, LDAPS, and web interfaces.

The container joins both `freeipa-net` and the external `mp_integration_net` network, allowing other containers such as midPoint to reach it at `freeipa-server:389`.

## Usage

1. Create the shared integration network if it does not exist:

   ```bash
   docker network create mp_integration_net
   ```

2. Set `FREEIPA_PASSWORD` in `.env`, or export it in your shell.

3. Start the server:

   ```bash
   docker compose -f freeIPA/docker-compose.yml up -d
   ```

4. Open `https://localhost` or use `https://ipa.example.test`.

View logs and stop the stack:

```bash
docker compose -f freeIPA/docker-compose.yml logs -f
docker compose -f freeIPA/docker-compose.yml down
```

Use `docker compose -f freeIPA/docker-compose.yml down -v` only when you want to delete the persisted FreeIPA data.

## Links

- [FreeIPA project](https://www.freeipa.org/)
- [FreeIPA Docker documentation](https://www.freeipa.org/page/FreeIPA_in_Docker)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
