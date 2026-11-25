# Configuration

Lights Pi uses two `.env` files:

- **Workstation `.env`** (next to `lightsctl.sh`): how to reach the Pi,
  provisioning, landing-page text, CLI scene generation.
- **Pi `~/control-server/.env`**: the control server's own settings (AI
  provider, password, branding). `scripts/deploy.sh` never copies `.env`, so
  edit this one on the Pi (`./lightsctl.sh ssh`) or push it with
  `./lightsctl.sh env-sync`.

## Environment Variables

Copy the example file to get started:

```bash
cp .env.example .env
```

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PI_HOST` | Hostname or IP of your Pi | `lights.local` |
| `PI_USER` | SSH username | `pi` |
| `WIFI1_SSID` | Primary WiFi network name | `MyNetwork` |
| `WIFI1_PSK` | Primary WiFi password | `secret123` |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PI_HOSTNAME` | mDNS hostname set on the Pi | `lights` |
| `QLC_PORT` | QLC+ web UI port | `9999` |
| `SSH_KEY` | Path to SSH private key | — |
| `BACKUP_STORAGE` | Local backup directory | `./backups` |
| `WIFI2_SSID` | Secondary WiFi network | — |
| `WIFI2_PSK` | Secondary WiFi password | — |
| `AI_PROVIDER` | AI backend: `openai`, `anthropic`, or `ollama` | `openai` |
| `AI_API_KEY` | API key for the chosen provider | — |
| `AI_MODEL` | Model name (e.g. `gpt-4.1`) | `gpt-4.1` |
| `AI_SCENE_STYLE` | Default scene style | `complete` |
| `TAILSCALE_HOST` | Pi's MagicDNS name, used when `PI_HOST` is unreachable | — |

### Control server variables (Pi `.env`)

| Variable | Description | Default |
|----------|-------------|---------|
| `AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL` | Provider for Scenes and Chat | `openai` |
| `AI_PROVIDER_FAILOVER` | Ordered list, e.g. `anthropic,openai`, tried in turn | — |
| `LIGHTS_PASSWORD` | Shared login password; unset means no login | — |
| `FLASK_SECRET_KEY` | Session-signing key; set it so restarts keep sessions | random |
| `BRAND_NAME`, `BRAND_SHORT_NAME`, `BRAND_ACCENT` | Install name and accent colour, see [[Customization]] | `Lights Pi`, `#ff6a1f` |
| `CHAT_DB_PATH` | SQLite file for chat history | `~/.qlcplus/chat_history.db` |
| `OSC_ENABLED`, `OSC_LISTEN_PORT` | OSC input | on, port `8000` |
| `MOCK_DMX` | `1` runs without QLC+ or DMX hardware (development) | off |

### MCP Server Variables (Optional)

Used by `lighting-mcp.service` when the MCP server is installed.

| Variable | Description | Default |
|----------|-------------|---------|
| `MCP_HOST` | Bind address; empty means all interfaces, IPv4 and IPv6 | _(empty)_ |
| `MCP_PORT` | Port the MCP endpoint listens on | `5001` |
| `MCP_PATH` | Streamable HTTP mount path | `/mcp` |
| `CONTROL_URL` | Where the MCP server reaches the Flask control server | `http://localhost:5000` |
| `LIGHTS_PASSWORD` | When set, `/mcp` requires `Authorization: Bearer <password>` | — |
| `MCP_BEARER_TOKEN` | Fallback token for installs without `LIGHTS_PASSWORD` | — |
| `MCP_HTTP_TIMEOUT` | Seconds for upstream Flask calls | `30` |

> **Note:** Use `PI_HOSTNAME`, not `HOSTNAME` — the latter is a macOS shell builtin.

## QLC+ Configuration

QLC+ workspaces (`.qxw` files) define your fixture layout, scenes, and show sequences.

### Deploying a Workspace

```bash
./lightsctl.sh deploy-workspace my-show.qxw
```

### Pulling the Current Workspace

```bash
./lightsctl.sh pull-workspace
```

### Multiple workspaces

Since v2.16.0 you can keep several workspaces on the Pi (one per production
or venue) and switch between them from the **Diagnostics** tab, the API
(`/api/workspaces`) or the MCP workspace tools. Fixture groups and the
last-look snapshot are kept per workspace.

## Network Configuration

### Static IP

For production setups, assign a static IP:

```bash
./lightsctl.sh static-ip 192.168.1.100/24 192.168.1.1
```

### Dual WiFi

`WIFI1_*` and `WIFI2_*` are used at provisioning time. To add a network
later, use NetworkManager through the CLI (editing `wpa_supplicant.conf`
does not persist on current Raspberry Pi OS):

```bash
./lightsctl.sh wifi-add-network "<ssid>" "<password>" [priority]
```

## Security Hardening

The `harden` command applies security best practices:

```bash
./lightsctl.sh harden
```

This enables:
- UFW firewall (allows SSH + QLC+ web UI). Additional ports are opened automatically when `control-install` and `mcp-install` run.
- Hardware watchdog (auto-reboot on hang)
- Unattended security upgrades
- USB device permissions for ENTTEC

## Branding & Customization

Name the install, set its accent colour, and add a logo or `theme.css`.
See [[Customization]] for the full guide.

```bash
# On the Pi, in ~/control-server/.env:
BRAND_NAME="Your Studio"
BRAND_SHORT_NAME="Studio"
BRAND_ACCENT="#ff6a1f"
# then: sudo systemctl restart lighting-control
```

## Remote Access (Tailscale)

For accessing your Pi from outside the local network, see [[Tailscale]].
