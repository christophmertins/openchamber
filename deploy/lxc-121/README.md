# OpenChamber-LXC (CT 121)

OpenChamber + OpenCode als Docker-Container auf dem Proxmox-Host `pve` (192.168.1.2).
Dieses Verzeichnis ist die Quelle des Images; deployt wird nach `/opt/openchamber` auf CT 121.

## Container

| | |
|---|---|
| VMID | 121 |
| Hostname | `openchamber` |
| IP | `192.168.1.121/16`, GW `192.168.1.1` (statisch) |
| OS | Debian 13, unprivileged, `features: nesting=1,keyctl=1,fuse=1` |
| Ressourcen | 4 Kerne, 4 GB RAM, 2 GB Swap, 32 GB auf `local-zfs` |
| Deploy-Verzeichnis | `/opt/openchamber` |

## Dienst

| | |
|---|---|
| Container | `openchamber` (`openchamber:local`, `restart: unless-stopped`) |
| Port | 3000 → `192.168.1.121:3000` |
| UI-Passwort | `/opt/openchamber/.env` (`OPENCHAMBER_UI_PASSWORD`) |
| GitHub | `gh` im Image; Token als `GH_TOKEN` in `/opt/openchamber/.env` (Quelle: `data/openchamber/github-auth.json`) |
| Versionen | OpenChamber 2.7.1, OpenCode 2.3.0, Node 24 |
| Daten | `/opt/openchamber/data/*` (Config + OpenCode-State), `/opt/openchamber/workspaces` |
| Projektpfade | `/opt/openchamber/users` → `/Users` im Container: die Mac-Pfade (`/Users/cmertins/...`) bleiben unverändert, damit Sessions und Projekt-Einträge gültig bleiben |

Das Image wird aus dem `Dockerfile` gebaut (Node-24-Slim + globales
`@openchamber/web` und `@opencode/cli`), nicht aus den Upstream-Quellen.
Das UI-Passwort ist im Docker-Betrieb Pflicht, weil der Server auf `0.0.0.0` lauscht.

## LAN-Adresse für Clients (wichtig im Docker-Betrieb)

Im Container kennt der Server nur `172.18.0.2` und bietet genau das als
LAN-Kandidaten an (`GET /api/client-auth/connection/candidates`,
`/api/client-auth/pairing/transports`). Für iPhone/Desktop ist diese Adresse
unerreichbar, also fällt jedes Gerät auf den Relay
(`wss://relay.openchamber.dev`) zurück – im WLAN fühlt sich das wie ständige
Verbindungsabbrüche an. Deshalb in `/opt/openchamber/.env` setzen:

```bash
OPENCHAMBER_LAN_URL=http://192.168.1.121:3000
```

Danach `docker compose up -d` (env_file wird nur beim Recreate gelesen).
Gepaarte Geräte holen die neue Adresse beim nächsten Verbinden selbst.

## Python-Werkzeuge im Image

Alles unter `/home/openchamber/.venv` (Python 3.13, per `uv`), weil Debian
bookworm nur 3.11 mitbringt und `hass-mcp` / `unifi-network-mcp` >= 3.13
verlangen. `proxmox-mcp` und `hass-mcp` hängen an `mcp<2`, die übrigen an
`mcp>=2` – daher zwei venvs:

- `.venv`: graphify, code-review-graph, unifi-network-mcp, immich-photo-manager, paperless-mcp
- `.venv-mcp1`: proxmox-mcp, hass-mcp
- `uv tool install ha-mcp` legt `~/.local/bin/ha-mcp` ab

`graphify install --platform opencode` schreibt Skill und Hook nach
`~/.config/opencode/skills|plugins` (gemountet, überlebt Recreate).
`code-review-graph install` kennt in 2.3.9 kein `--platform` und schreibt nur
eine Claude-Datei (`.mcp.json`), deshalb ist der Server in `opencode.jsonc`
direkt mit `code-review-graph serve` eingetragen.

## MCP-Server

Eingetragen in `~/.config/opencode/opencode.jsonc` unter `mcp.servers`.
Die Wrapper in `~/.config/opencode/bin/` laden ihre Zugangsdaten aus
`~/.config/openchamber/secrets/mcp.env` (0600, nicht im Repo) und starten
den jeweiligen Server:

| Server | Wrapper | Zugang |
|---|---|---|
| `proxmox` | `mcp-proxmox.sh` | API-Token `root@pam!openchamber` |
| `paperless` | `mcp-paperless.sh` | `PAPERLESS_TOKEN` (DRF-Token) |
| `immich` | `mcp-immich.sh` | API-Key (nur Lesen) |
| `unifi` | `mcp-unifi.sh` | API-Key aus der UniFi-OS-Konsole (`UNIFI_NETWORK_HOST` **ohne** `https://`) |
| `homeassistant` | — | `ha-mcp` mit `HOMEASSISTANT_TOKEN` |
| `context7` | — | remote `https://mcp.context7.com/mcp`, kein Key nötig |
| `code-review-graph` | — | `.venv/bin/code-review-graph serve` (Graph je Repo, `code-review-graph build`) |

### UniFi-Zugang

`UNIFI_NETWORK_HOST=10.0.0.1` (nur Host, kein Schema – mit `https://` scheitert der
Capability-Probe des Servers). Ein API-Key aus der UniFi-OS-Konsole reicht nur für
Inventar-Lesevorgänge (Geräte, Clients, Netzwerke). Alles mit Live-Statistik
(`unifi_get_network_health`, `…_stats`, DPI) verlangt zusätzlich
`UNIFI_NETWORK_USERNAME`/`UNIFI_NETWORK_PASSWORD`, sonst antwortet der Server mit
„requires Network session authentication".

## Betrieb

```bash
ssh root@192.168.1.121
cd /opt/openchamber
docker compose up -d --build      # nach Dockerfile-Änderung
docker compose logs -f
curl -s http://127.0.0.1:3000/health
```

Auf dem Host:

```bash
pct status 121
pct enter 121
```

## Zugriff von außen

`https://oc.mertins.duckdns.org` → DuckDNS → Heim-IP → **Nginx-Proxy-Manager-Add-on
auf Home Assistant** (`192.168.1.156`), Proxy-Host 16, mit `auth_request` gegen
`oauth2-proxy` (`10.0.0.225:4180`, Keycloak `auth.mertins.duckdns.org`, Client
`openchamber`). Der Upstream zeigt auf `192.168.1.121:3000`.

Die NPM-Konfiguration liegt im Add-on-Verzeichnis
`/app_configs/a0d7b954_nginxproxymanager/` (SQLite `database.sqlite` plus die
generierten Dateien unter `nginx/proxy_host/`). Geändert werden müssen **beide**:
der Datensatz in der DB und die generierte `.conf`; NPM schreibt die Dateien beim
Neustart nicht neu. Danach `ha addons restart a0d7b954_nginxproxymanager`.
