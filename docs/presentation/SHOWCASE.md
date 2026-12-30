<p align="center"><img src="images/banner-en.png" alt="Cloud Hermes Management"></p>

# Cloud Hermes Management: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Install Hermes Agent on an Ubuntu server and run it through a dashboard and an API.

Download: [PowerPoint](cloud-hermes-management-en.pptx) · [PDF](cloud-hermes-management-en.pdf)

## What the installer takes care of

| Before | With this project |
| --- | --- |
| Python, Node, Caddy and systemd are set up by hand | One command, about three minutes on a fresh VPS |
| A dashboard on the internet needs its own protection | Caddy asks for a token once, then sets a 30-day cookie |
| Changing a model or a key means an SSH session | 73 API endpoints cover models, channels, logs and updates |

## What you get on the server

<img src="images/features-en.png" alt="Dashboard over HTTPS; Management API; 15 provider templates; Chat channels; Roles and rules; Local document search">

## How a request reaches Hermes

<img src="images/flow-en.png" alt="Browser → Caddy → Dashboard → Gateway">

## Services and folders

| Part | What it does |
| --- | --- |
| hermes-gateway | Connects Hermes to the chat channels |
| hermes-dashboard | Web interface, port 9119, local only |
| hermes-mgmt | Management API, port 9997 |
| hermes-rag | Optional document search, port 9998, local only |
| config/ | Provider, channel, role and rule templates |
| install.sh, bootstrap.sh | Installer, and first-boot script for cloud-init |
| management-api/, rag-mcp/ | Python source and tests |

## From an empty VPS to a bot

1. Run install.sh as root on Ubuntu 24.04
2. Open the dashboard link that the installer prints
3. Choose a provider, enter its key and pick a model
4. Connect a channel, then send the bot a message

```bash
# on a fresh Ubuntu 24.04 VPS, as root
curl -fsSL https://raw.githubusercontent.com/\
hitechcloudvn/cloud-hermes-management/main/install.sh | bash

# afterwards
MGMT_KEY=$(grep ^HERMES_MGMT_API_KEY /opt/hermes/.env \
  | cut -d= -f2)
curl -H "Authorization: Bearer $MGMT_KEY" \
  http://localhost:9997/api/status
```

## Before you use it

- **Runs as root.** In v0.1 every service uses the root account
- **API port is open and uses HTTP.** Port 9997 does not go through Caddy; restrict it to your own IP addresses
- **Zalo uses an unofficial API.** Connect a secondary account, or install with --skip-zalo
- **Ubuntu 24.04 only.** Other systems are not supported

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](cloud-hermes-management-en.pdf)
