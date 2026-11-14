# openchamber

Persönliche Konfiguration von OpenCode und OpenChamber (macOS).

## Inhalt

| Pfad | Quelle | Zweck |
|---|---|---|
| `opencode/opencode.jsonc` | `~/.config/opencode/opencode.jsonc` | Provider (Ollama, vLLM, llama.cpp), MCP-Server, Referenzen, Plugins |
| `opencode/AGENTS.md` | `~/.config/opencode/AGENTS.md` | Globale Agent-Hinweise (u. a. NanoKVM) |
| `opencode/package.json` | `~/.config/opencode/package.json` | Plugin-Abhängigkeit `@opencode-ai/plugin` |
| `opencode/snippet/cpd.md` | `~/.config/opencode/snippet/cpd.md` | Eigener Snippet |
| `openchamber/settings.json` | `~/.config/openchamber/settings.json` | Theme, Permission-Modus, Relay, Modell-Listen, Benachrichtigungen |
| `openchamber/preferences.json` | `~/.config/openchamber/preferences.json` | Themes, Favoriten-Modelle, Benachrichtigungen |
| `deploy/lxc-121/` | `/opt/openchamber` auf CT 121 | Docker-Deployment (Dockerfile, compose, Betriebsnotizen) |

Skills und Plugins kommen nicht aus eigenen Dateien, sondern aus den Einträgen in `opencode.jsonc`:

- `plugins`: `superpowers` (git+https://github.com/obra/superpowers.git), `@dietrichgebert/ponytail`
- `references.cyber-skills`: `mukul975/Anthropic-Cybersecurity-Skills`

Beim Start installiert OpenCode diese selbst nach `~/.cache/opencode/packages` bzw. `~/.cache/opencode/npm`.

## Nicht enthalten

Chats, Logs, Sprachmodelle, Laufzeitdaten (`run/`, `relay-*`, `jwt-secret`, `*-identity.json`), `auth.json` und alle Zugangsdaten. Tokens sind durch `{env:VAR}` ersetzt.

Keine absoluten Pfade: Projektliste, `lastDirectory`, `homeDirectory`, `opencodeBinary` und die Session-Permissions fehlen, weil sie maschinen- bzw. sitzungsgebunden sind. Projekte nach dem Restore in der UI wieder hinzufügen.

## Wiederherstellen

```sh
cp opencode/opencode.jsonc opencode/AGENTS.md opencode/package.json ~/.config/opencode/
cp -R opencode/snippet ~/.config/opencode/
cp openchamber/settings.json openchamber/preferences.json ~/.config/openchamber/
(cd ~/.config/opencode && npm install)
```

## Benötigte Umgebungsvariablen

| Variable | Verwendung |
|---|---|
| `HOMEASSISTANT_TOKEN` | MCP-Server `homeassistant` (`ha-mcp`) |
| `NANOKVM_MCP_TOKEN` | MCP-Server `nanokvm` (Remote-KVM) |

Zugangsdaten stammen aus Home Assistant (Profil → Sicherheit → Token) bzw. NanoKVM (Web-UI → MCP).
