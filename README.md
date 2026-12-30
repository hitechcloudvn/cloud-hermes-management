<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Cloud Hermes Management: Install Hermes Agent on an Ubuntu server and run it through a dashboard and an API"></p>

# Cloud Hermes Management

**English** · [Tiếng Việt](README.vi.md)

One script turns an Ubuntu 24.04 VPS into a [Hermes Agent](https://github.com/NousResearch/hermes-agent) server: the gateway, the web dashboard behind HTTPS, and a REST API for remote management. Everything runs directly under systemd, without Docker. This project is not affiliated with Nous Research. Current version: v0.1.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/cloud-hermes-management-en.pptx), [PDF](docs/presentation/cloud-hermes-management-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What you get on the server: Dashboard over HTTPS; Management API; 15 provider templates; Chat channels; Roles and rules; Local document search"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Browser → Caddy → Dashboard → Gateway"></p>

## Install

You need a fresh Ubuntu 24.04 server and root access.

```bash
curl -fsSL https://raw.githubusercontent.com/hitechcloudvn/cloud-hermes-management/main/install.sh | bash
```

The script finds the host name itself, or uses `<IP>.sslip.io` when there is none. With your own domain and document search:

```bash
curl -fsSL https://raw.githubusercontent.com/hitechcloudvn/cloud-hermes-management/main/install.sh | \
  bash -s -- --domain hermes.example.com --with-rag
```

| Option of `install.sh` | Meaning |
|---|---|
| `--domain <name>` | Domain that already points to the server |
| `--mgmt-key <key>` | Use this API key instead of a random one |
| `--ref <ref>` | Version of Hermes Agent to install |
| `--with-rag` | Add document search |
| `--skip-zalo` | Do not install the Zalo plugin |
| `--skip-hermes` | Update only the management part |

For cloud-init, use `bootstrap.sh`, which writes the settings (`--mgmt-key`, `--gateway-token`, `--auth-token`, `--domain`) and installs after the first reboot. When it finishes, the installer prints:

```text
Dashboard:       https://<HOSTNAME>/?token=<AUTH_TOKEN>
Management API:  http://<IP>:9997
AUTH_TOKEN       opens the dashboard
MGMT_API_KEY     bearer key of the management API
GATEWAY_TOKEN    used by the Hermes gateway
```

Open the dashboard link once in every browser you use. Caddy stores a cookie for 30 days and removes the token from the address.

## Configure

In the dashboard, or on the command line with `hermes gateway setup` and `hermes model`, or through the API:

```bash
MGMT_KEY=$(grep ^HERMES_MGMT_API_KEY /opt/hermes/.env | cut -d= -f2)
API=http://localhost:9997

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"openai","api_key":"sk-..."}' $API/api/config/api-key

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"openai","model":"<model-name>"}' $API/api/config/provider

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"token":"<telegram-bot-token>"}' $API/api/channels/telegram
```

## Operate

```bash
systemctl status hermes-gateway hermes-dashboard hermes-mgmt caddy
journalctl -u hermes-gateway -f
systemctl restart hermes.target

curl -X POST -H "Authorization: Bearer $MGMT_KEY" http://localhost:9997/api/upgrade
curl -X POST -H "Authorization: Bearer $MGMT_KEY" http://localhost:9997/api/upgrade-mgmt
```

Settings and tokens are in `/opt/hermes/.env`. Hermes keeps its own data in `/root/.hermes/`.

## Document search

With `--with-rag`, a fourth service lets the agent search your own files. Text is turned into vectors on the server, nothing is sent to an outside embedding service:

```bash
cp ~/my-docs/*.{md,txt,pdf} /opt/hermes-rag/docs/
hermes-rag ingest
hermes-rag stats
```

Details and model choice: [rag-mcp/README.md](rag-mcp/README.md).

## Zalo

The Zalo plugin is installed by default. It uses an **unofficial** Zalo Web API, so use a **secondary number**: bulk messages and friend requests can get an account banned. The account that scans the QR code becomes the bot; the owner is another account that gives commands. Use `--skip-zalo` to leave it out.

## Architecture

```text
Internet
  |-- :80, :443 -- Caddy
  |                  |-- ?token=<AUTH_TOKEN>  -> cookie, then redirect
  |                  |-- cookie               -> dashboard 127.0.0.1:9119
  |                  '-- neither              -> 403
  '-- :9997 ------ management API (bearer key)

On the server only: dashboard :9119, Zalo sidecar :3838, RAG :9998
```

The API is not behind Caddy because the dashboard also uses the `/api/` path. Traffic on port 9997 is plain HTTP, so allow it only from trusted addresses or through a VPN.

## Security

- The firewall opens 22 (rate limited), 80, 443 and 9997. Everything else is closed.
- Keys are 64 hexadecimal characters; passwords are hashed with bcrypt.
- Ten failed logins from one address lock it for 15 minutes.
- API answers show only the last four characters of a secret.
- `/api/cli` accepts a fixed list of Hermes commands.
- In v0.1 the services run as root.

## Documentation

- [Reference](docs/REFERENCE.md): file layout, all 73 endpoints with examples, test results, troubleshooting, rollback
- Live OpenAPI description: `http://<IP>:9997/openapi.json`
- [CHANGELOG.md](CHANGELOG.md)

## Development

```bash
cd management-api
uv venv .venv --python 3.11
source .venv/bin/activate
uv pip install -e '.[dev]'
cd ..
uv pip install numpy pypdf
python -m pytest -q
```

The suite has 175 tests (159 for the management API, 16 for document search). A smoke test against a live VPS on 2026-05-11 passed 34 of 34 endpoints; 8 were skipped because they stop services or stream data.

## License

MIT, see [LICENSE](LICENSE). `hermes-agent` is a separate project of Nous Research under the MIT License; this project is not affiliated with Nous Research. The deployment pattern is inspired by OpenClaw.

## Repositories

[![CI](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/cloud-hermes-management>
- GitLab: <https://gitlab.com/hitechcloudvn/cloud-hermes-management>

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
