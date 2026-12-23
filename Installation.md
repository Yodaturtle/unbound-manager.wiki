## Requirements

- Docker with the Compose plugin, on amd64 or arm64
- For the own resolver: port 53 (TCP and UDP) free on one address of the host, and outgoing DNS traffic to the internet
- For OPNsense: an API key of a firewall user. The required privileges are listed under **Settings → Connection**
- A reverse proxy with HTTPS for access from other devices

## 1. Get the Compose file

```sh
mkdir unbound-manager && cd unbound-manager
```

With the own resolver (a firewall can be connected as well):

```sh
curl -fsSL -o compose.yml https://raw.githubusercontent.com/Yodaturtle/unbound-manager/main/compose.resolver.example.yml
```

Only with a firewall:

```sh
curl -fsSL -o compose.yml https://raw.githubusercontent.com/Yodaturtle/unbound-manager/main/compose.opnsense.example.yml
```

## 2. Create the encryption key

```sh
openssl rand -hex 32 > encryption_key
```

The key encrypts stored API keys and client secrets. The container user (65532) has to be able to read the file. Keep a copy in another place.

## 3. Adjust compose.yml

| Entry | Value |
| --- | --- |
| `TZ` | your time zone |
| `TRUSTED_PROXIES` | address of your reverse proxy, as the container sees it |
| `127.0.0.1:53:53` | replace `127.0.0.1` with the address of the host that your devices use |

Do not make port 53 reachable from the internet.

## 4. Start

```sh
docker compose pull
docker compose up -d
```

The interface listens on `127.0.0.1:8080`. Point your reverse proxy there.

## 5. First steps

1. Open the application and create the administrator account. Until then, anyone who reaches the address can do this, so finish this step before you make the application available.
2. Open **Settings → Connection**, check the own resolver or the firewall and select **Activate**. Saving a connection does not activate it. If the firewall has an address in the internal network, tick **Allow internal address**.
3. If the firewall uses a certificate of its own, compare the shown fingerprint with the one on the firewall and confirm it.
4. For the own resolver: enter the address of the host as DNS server in your DHCP settings.

![Login](images/login.png)

## Update

Back up the volume `data` and the file `encryption_key` first. Then:

```sh
docker compose pull
docker compose up -d
```
