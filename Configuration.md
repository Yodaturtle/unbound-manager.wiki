Almost everything is set in the interface. Only details of the environment come from variables in `compose.yml`.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `ENCRYPTION_KEY`, `ENCRYPTION_KEY_FILE` | created in the data directory | 64 hexadecimal characters |
| `PUBLIC_URL` | empty | public address, required for OpenID Connect |
| `TRUSTED_PROXIES` | empty | addresses or networks of reverse proxies, separated by commas |
| `RESOLVER_DIR` | empty | shared directory of both containers; enables the own resolver |
| `RESOLVER_HOST` | `resolver` | name or address of the resolver container |
| `RESOLVER_PORT` | `53` | port of the resolver inside the container |
| `OPNSENSE_URL`, `OPNSENSE_API_KEY(_FILE)`, `OPNSENSE_API_SECRET(_FILE)` | empty | replace the values stored in the interface; an address set here may be internal |
| `OIDC_CLIENT_SECRET(_FILE)` | empty | replaces the client secret stored in the interface |
| `AUTH_LOG_FILE` | empty | writes logins to a file, for example `/data/auth.log` |
| `LISTEN_ADDRESS` | `:8080` | address of the web server |
| `DATA_DIR` | `/data` | database and downloaded lists |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` |

## Users and roles

| Role | Permissions |
| --- | --- |
| Read | see entries, run query tests |
| Edit DNS | also change zones, records, aliases and templates |
| Administration | everything, including resolver, users and settings |

### Forgotten password

If nobody can sign in any more, this command sets a new random password for the emergency administrator and ends the sessions of the account. Another local account can be named at the end.

```sh
docker exec unbound-dns-manager unbound-dns-manager reset-password
```

## Login with OpenID Connect

**Settings → Login** connects Keycloak, Microsoft Entra ID or any other OpenID Connect provider. The page shows the addresses to enter at the provider. Groups or roles of the provider are assigned to the roles above. If the provider has an address in the internal network, tick **Allow internal address**. The local login remains available at `/login?local=1`.

## fail2ban

With `AUTH_LOG_FILE`, every login is written as one line:

```text
2026-01-31T12:00:00Z auth_failed ip=192.0.2.20 user="name" reason=invalid_credentials
```

Matching filter:

```ini
failregex = ^\S+ auth_failed ip=<HOST>\s
```

## Retention and privacy

**Settings → Retention** sets how long logs and statistics are kept; every period can also be set to *Forever*. **Settings → Privacy** shows what is stored and for how long, and exports the report.

![Privacy report](images/privacy-report.png)
