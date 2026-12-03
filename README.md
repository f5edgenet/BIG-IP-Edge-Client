# F5 BIG-IP Edge Client — Enterprise SSL/TLS VPN & Zero-Trust Network Access for Windows

![OS](https://shields.io)
![Protocol](https://shields.io)
![Auth](https://shields.io)
![Deployment](https://shields.io)

**F5 BIG-IP Edge Client** is a standalone **enterprise SSL/TLS VPN and remote access client** for Windows. Built to connect managed and remote endpoints to corporate networks via **F5 BIG-IP Access Policy Manager (APM)** gateways, it establishes encrypted Layer 3 tunnels and per-application tunnels with automated roaming, endpoint posture inspection, and pre-logon machine tunnel support.

[Connection Flow](#vpn-connection--tunnel-architecture) • [Core Features](#enterprise-vpn-capabilities) • [CLI Automation (`f5fpc`)](#command-line-interface-f5fpcexe) • [Silent MSI Deployment](#silent-enterprise-deployment-msi--intune) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### VPN Connection & Tunnel Architecture

Unlike legacy browser plugins, BIG-IP Edge Client runs as a persistent native Windows service and virtual network adapter outside the browser session:

```text
[ Windows 10 / 11 Endpoint ]                          [ F5 BIG-IP APM Gateway ]
  f5fpclientW.exe / F5MachineTunnelService              Virtual Server (TCP/UDP 443)
       │                                                         │
       ├── 1. Pre-Logon Machine Tunnel (Optional) ──────────────►│ Domain GPO / AD Auth
       ├── 2. Endpoint Posture Check (f5wininfo / Antivirus) ───►│ APM Access Policy
       ├── 3. Identity Auth (SAML / OAuth / Cert / YubiKey) ────►│ IdP Verification
       ├── 4. Encrypted TLS 1.3 / DTLS Tunnel Established ◄─────►│ Split / Full Tunneling
       └── 5. Seamless Network Roaming (Wi-Fi <-> LTE) ─────────►│ Auto-Reconnect Session
```

---

### Enterprise VPN Capabilities

* **TLS 1.3 & DTLS Transport:** Establishes high-throughput encrypted VPN tunnels with automatic fallback and seamless session persistence across network drops or Wi-Fi/cellular roaming.
* **Always Connected & Machine Tunnels:** Supports pre-Windows-logon device tunnels (`F5MachineTunnelService`) for Active Directory domain authentication, Group Policy updates, and SCCM/Intune management before user sign-in.
* **Modern Identity & Passwordless Auth:** Integrates with SAML 2.0, OAuth/OIDC, Kerberos, client certificates, and **FIDO2 / YubiKey** hardware security keys.
* **Granular Split & App Tunneling:** Routes corporate subnets through the encrypted tunnel while keeping local LAN or trusted cloud traffic direct, plus kill-switch enforcement when disconnected.
* **Native Windows 11 x64 & ARM64 Support:** Full compatibility with modern Windows 11 `24H2`/`25H2` and Snapdragon/ARM64 endpoints.

---

### Command-Line Interface (`f5fpc.exe`)

Automate VPN connections, monitor tunnel status, or trigger scripts using the bundled `f5fpc.exe` CLI controller (located in `%ProgramFiles(x86)%\F5 VPN\` or `%ProgramFiles%\F5 VPN\`):

```cmd
:: 1. Connect to a BIG-IP APM gateway in blocking mode
f5fpc.exe -start /h ://company.com /u username

:: 2. Establish a named session and launch an App Tunnel in non-blocking mode
f5fpc.exe -start /nb /h vpn.company.com /u username /p password /n corp:vpn /n internal:apptunnel

:: 3. Query active VPN session IDs, connection status, and assigned favorites
f5fpc.exe -info

:: 4. View configured APM gateways in the local profile
f5fpc.exe -profile

:: 5. Disconnect a specific session ID cleanly
f5fpc.exe -stop /s 15
```

---

### Silent Enterprise Deployment (MSI / Intune)

For mass deployment via **Microsoft Intune**, **SCCM/MECM**, or **Group Policy (GPO)**, extract `f5fpclients.msi` from `BIGIPEdgeClient.exe` and deploy silently:

```cmd
:: Silent unattended installation (zero UI, no automatic reboot)
msiexec.exe /i "f5fpclients.msi" /qn /norestart /L*v "%ProgramData%\F5Install.log"

:: Upgrade or repair existing Edge Client components
msiexec.exe /i "f5fpclients.msi" /qb REINSTALL=ALL REINSTALLMODE=aomus /norestart
```

---

### Troubleshooting & FAQ

**How do I fix BIG-IP Edge Client stuck at `"Initializing..."` after a Windows 11 feature update (`24H2`/`25H2`)?**
In-place Windows feature upgrades can reset or unbind the virtual PPP/VPN network adapter driver. Repair the component installation via elevated CMD:
```cmd
msiexec.exe /fa "f5fpclients.msi" /qn /norestart
```
Alternatively, uninstall **BIG-IP Edge Client Components** from `appwiz.cpl`, reboot Windows, and run a clean installation.

**Where are the diagnostic logs and troubleshooting utility located?**
Run `f5wininfo.exe` (F5 Client Troubleshooting Utility) to collect connection logs, routing tables, DNS dynamic update states, and adapter diagnostics into a single support bundle.

**What core executables does BIG-IP Edge Client install on Windows?**
* `f5fpclientW.exe` — Main Windows GUI client and system tray controller.
* `f5fpc.exe` — Command-line VPN session controller.
* `f5vpn.exe` / `f5PolicyServer.exe` — Background tunnel service and endpoint posture inspection engine.

---

> **Search Keywords & Related Topics:** `BIG-IP Edge Client` • `F5 VPN Client Windows 11` • `BIGIPEdgeClient.exe` • `f5fpclients.msi` • `f5fpc.exe CLI` • `F5 APM SSL VPN` • `BIG-IP Edge Client Stuck at Initializing` • `F5 Machine Tunnel Windows` • `Silent Install BIG-IP Edge Client` • `TLS 1.3 Enterprise VPN` • `ARM64 F5 VPN`
