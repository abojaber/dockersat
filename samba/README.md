# Samba AD DC

## Description

This folder provides a Samba Active Directory Domain Controller for local development and integration testing. The stack provisions an AD domain and exposes LDAP, LDAPS, Kerberos, SMB, and RPC services.

## Usage

1. Set `SAMBA_ADMIN_PASSWORD`, `SAMBA_REALM`, `SAMBA_DOMAIN`, and `SAMBA_DNS_FORWARDER` in `.env`.

2. Start the Domain Controller:

   ```bash
   docker compose -f samba/docker-compose.yml up -d
   ```

3. The default container configuration uses:

   - Hostname: `dc1`
   - Realm: `AD.EXAMPLE.TEST`
   - NetBIOS domain: `AD`

View logs and stop the stack:

```bash
docker compose -f samba/docker-compose.yml logs -f
docker compose -f samba/docker-compose.yml down
```

Use `docker compose -f samba/docker-compose.yml down -v` only when you want to delete the persisted Samba configuration and domain data.

## Links

- [Samba project](https://www.samba.org/)
- [Samba AD DC documentation](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller)
- [Compose file](docker-compose.yml)
- [Repository root](../README.md)
