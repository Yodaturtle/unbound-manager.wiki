## Container image

```sh
git clone https://github.com/Yodaturtle/unbound-manager.git
cd unbound-manager
cp compose.resolver.example.yml compose.yml   # or compose.opnsense.example.yml
openssl rand -hex 32 > encryption_key
```

Enable the line `build: .` in `compose.yml`, then:

```sh
docker compose build
docker compose up -d
```

## Program without Docker

Go 1.27 and Node.js 24 are required. The web interface has to be built first, because it becomes part of the program.

```sh
cd web && npm ci && npm run build && cd ..
CGO_ENABLED=0 go build -trimpath -o unbound-dns-manager ./cmd/unbound-dns-manager
DATA_DIR=./data ./unbound-dns-manager serve
```

The own resolver is a second process (`unbound-dns-manager resolver`) and also needs `unbound`, `unbound-checkconf` and the DNSSEC root key. The container image contains them.

## Tests

```sh
cd web && npm ci && npm run build && npm run check && npm test && cd ..
go test ./...
```
