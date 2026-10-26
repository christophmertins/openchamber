# Globale Hinweise

## NanoKVM (Sipeed) — Remote-KVM

- **Web-UI:** http://192.168.69.1/ · **Login:** `admin` / `$NANOKVM_PASSWORD`
- **Gerät:** NanoKVM (Sipeed), App/Firmware `2.5.2`, Hostname `kvm-71e7` (mDNS `kvm-71e7.local`), IP `192.168.69.1/16`, Gateway `192.168.1.1`
- **Zielrechner am KVM:** Windows 11, entsperrt; deutschsprachige Taskleiste.
- **MCP-Server:** `nanokvm`, registriert global in `~/.config/opencode/opencode.jsonc` (`mcp.servers.nanokvm`, `type: remote`, `oauth: false`).
  - URL: `http://192.168.69.1/api/mcp`
  - Auth-Header: `Authorization: Bearer $NANOKVM_MCP_TOKEN`
  - Server-Info: `nanokvm-cube-remote-control` v1.0.0, Protokoll `2025-06-18`
- **Tools (als `tools.nanokvm.*`):** `cube_screenshot`, `cube_move_mouse`, `cube_click_mouse`, `cube_scroll_mouse`, `cube_press_keys`, `cube_type_text`.

### Verhalten / Fallstricke
- `cube_screenshot` schlägt mit „temporarily unavailable" fehl, wenn die Bildschirmausgabe des Zielrechners schläft (`/api/vm/hdmi` → `signal:false`, Bild schwarz). Zuerst per `cube_press_keys` (z. B. `ShiftLeft`) oder `cube_move_mouse` wecken, dann Screenshot.
- Das Kontrollprotokoll ist der WebSocket `ws://192.168.69.1/api/ws` (binär: `0`=Heartbeat, `1`=Tastatur = 8-Byte-USB-HID-Report, `2`=Maus). Der **erste HID-Report nach Verbindungsaufbau wird verschluckt** – ggf. wiederholen.
- Aktivieren des MCP-Control-Mode (`/api/mcp/config` → `controlMode:"mcp"`) **stoppt den On-Device-Agenten `picoclaw`** (`updated_by:"mcp_preempt"`); dessen Runtime bleibt danach `stopped`.
- **Sicherheit:** kein HTTPS; der Web-Login „verschlüsselt" das Passwort nur mit dem fest im Frontend kodierten AES-Key `nanokvm-sipeed-2024` (CryptoJS/OpenSSL-Salted-Format) → faktisch im Klartext mitlesbar. Der MCP-Key steuert den Rechner vollständig.
- **Weitere Fähigkeiten über die Web-API:** Power/Reset-Taster per GPIO (`/api/vm/gpio`), virtuelle Medien als CD-ROM/USB-Image (`/api/storage/*`), HDMI-Steuerung, Netzwerk/DNS/WoL, Remote-Terminal & SSH-Server auf dem KVM, Firmware-Update, Tailscale-Erweiterung.

### Umgangsregeln
- Eingaben (Maus/Tastatur) wirken **sofort auf den echten Windows-Rechner**. Nur auf ausdrückliche Anweisung ausführen; bevorzugt rückgängig machbare Testhandlungen (z. B. Caps-Lock toggeln und zurücksetzen).
- Keine Power-/Reset-Aktion ohne klare Freigabe.
