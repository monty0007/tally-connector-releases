<div align="center">

<img src="https://img.shields.io/github/v/release/monty0007/tally-connector-releases?label=Latest%20Release&style=for-the-badge&color=0078D4" alt="Latest Release">
<img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D4?style=for-the-badge&logo=windows" alt="Platform">
<img src="https://img.shields.io/badge/Tally-ERP%209%20%7C%20Prime-FF6600?style=for-the-badge" alt="Tally">
<img src="https://img.shields.io/badge/License-Commercial-lightgrey?style=for-the-badge" alt="License">

# Tally Connector

**The secure bridge between your local Tally installation and Karobar AI.**

Push your Tally data to the cloud — no static IP, no open ports, no firewall changes required.

[**Download Latest →**](../../releases/latest) · [**View Changelog →**](../../releases)

</div>

---

## What is the Tally Connector?

The Tally Connector is a lightweight Windows service that runs silently in the background on any machine where Tally ERP is installed. It opens a single **outbound** WebSocket connection to the Karobar AI backend, receives data-fetch tasks, queries Tally locally, and returns results — all without ever exposing your machine to the internet.

```
Your Machine                                  Cloud
─────────────────────────────────             ────────────────────
  Tally ERP  ◄──── localhost ────►  Connector ──── wss:// ────►  Karobar AI
  (port 9000)                       (Windows Service)
```

> The connector never listens on a port. All traffic is initiated by the connector, outbound-only.

---

## Features

- **Zero network configuration** — works behind NAT, VPN, or strict firewalls
- **Automatic reconnection** — reconnects silently if the internet drops
- **Windows service** — auto-starts on boot, runs without a logged-in user
- **Tamper-resistant** — device credentials are HMAC-verified by the backend
- **Multi-company aware** — can query any company open in Tally
- **Lightweight** — ~40 MB single executable, no runtime dependencies

---

## System Requirements

| Requirement | Minimum |
|-------------|---------|
| OS | Windows 10 (64-bit) or Windows 11 |
| Tally | ERP 9 (any release) or Tally Prime |
| Tally port | 9000 (default) — must be enabled in Tally's HTTP server settings |
| Internet | Outbound HTTPS/WSS on port 443 |
| RAM | 50 MB (idle) |
| Disk | 100 MB |

---

## Installation

### Step 1 — Get a Registration Token

Contact your Karobar AI administrator. They will generate a one-time **Registration Token** for your organisation from the admin panel.

### Step 2 — Download the Installer

Go to [**Releases**](../../releases/latest) and download **`TallyConnectorSetup.exe`**.

### Step 3 — Run the Installer

1. Right-click `TallyConnectorSetup.exe` → **Run as Administrator**
2. Follow the on-screen wizard (default options are recommended)
3. Make sure **"Install as Windows service"** is checked
4. The setup wizard will launch automatically at the end

### Step 4 — Enter Your Details

The configuration wizard will ask for:

| Field | What to enter |
|-------|---------------|
| Registration Token | The token your administrator provided |
| Tally URL | Leave as `http://localhost:9000` unless Tally is on a different port |

Click **Confirm** — the connector registers itself, connects to the cloud, and begins syncing.

That's it. The connector runs silently from this point on and starts automatically on every reboot.

---

## Verifying It's Working

After installation, ask your Karobar AI administrator to open the **Admin Panel → Connector Agents** section. Your device should appear as **Online** within 30 seconds of installation.

You can also check the Windows service yourself:

1. Press `Win + R`, type `services.msc`, press Enter
2. Look for **TallyConnector** — Status should be **Running**

---

## Reconfiguring

If you need to change your Registration Token or Tally URL (e.g. after a server migration):

**Start Menu → Tally Connector → Configure Tally Connector**

This re-runs the setup wizard without uninstalling.

---

## File Locations

| Path | Contents |
|------|----------|
| `C:\Program Files\TallyConnector\TallyConnector.exe` | Connector binary |
| `C:\ProgramData\TallyConnector\.env` | Backend URL & Tally URL |
| `C:\ProgramData\TallyConnector\state.json` | Device credentials |
| Windows Service `TallyConnector` | Service entry (auto-start) |

---

## Uninstalling

Go to **Settings → Apps → TallyConnector → Uninstall**.

The uninstaller stops and removes the Windows service and wipes all credentials and configuration from `C:\ProgramData\TallyConnector`.

---

## Troubleshooting

<details>
<summary><strong>The connector is installed but shows Offline in the admin panel</strong></summary>

- Open `services.msc` and confirm the **TallyConnector** service is **Running**
- Check that port 443 outbound is not blocked by your firewall or proxy
- Re-run **Configure Tally Connector** from the Start Menu and confirm the Backend URL is correct

</details>

<details>
<summary><strong>Tally data is not syncing / "Tally not reachable" in logs</strong></summary>

- Open Tally → **F12 Configure → Advanced Configuration** → ensure **Enable ODBC Server** (or HTTP server) is set to **Yes** on port **9000**
- Confirm Tally is running and a company is open
- Verify the Tally URL in `C:\ProgramData\TallyConnector\.env` matches the port Tally is listening on

</details>

<details>
<summary><strong>Registration fails — "Invalid or expired token"</strong></summary>

- Tokens are single-use. Ask your administrator to generate a new token from the admin panel
- Make sure the system clock is accurate (token validation is time-sensitive)

</details>

<details>
<summary><strong>Windows Defender flags the installer</strong></summary>

The connector binary is compiled with `@yao-pkg/pkg` and may trigger SmartScreen on first run because the executable is not yet widely seen. Click **More info → Run anyway**, or ask your IT team to add an exclusion for `TallyConnector.exe`.

</details>

---

## Support

For installation help or to report an issue, contact your Karobar AI administrator or reach out to the Foetron Lab support team.

---

<div align="center">
<sub>Built with ♥ by <a href="https://foetronlab.com">Foetron Lab</a> · Powering <a href="#">Karobar AI</a></sub>
</div>
