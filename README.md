<div align="center">

# NEAI Connect

**Standalone Windows Desktop Companion for [NEAI](https://neai.link)**

Connect your local **Blender**, **Godot**, **KiCad**, **BIMCraft**, **Odoo**, and **Arduino** workspaces securely to the [NEAI](https://neai.link) multi-agent AI platform (`v1.1`) — with zero Python setup required.

<br/>

<a href="https://github.com/NichervanEmad/NEAI-Connect/releases/download/v1.1.0/NEAI-Connect-Setup.exe">
  <img src="assets/download-windows-button.svg" alt="Download NEAI Connect for Windows" width="420" />
</a>

<br/>

**[Direct Download: `NEAI-Connect-Setup.exe` (v1.1.0 · Windows 10/11 x64 · 31.6 MB)](https://github.com/NichervanEmad/NEAI-Connect/releases/download/v1.1.0/NEAI-Connect-Setup.exe)**

[Official Release Page (`v1.1.0`)](https://github.com/NichervanEmad/NEAI-Connect/releases/tag/v1.1.0) · [SHA-256 Checksum](https://github.com/NichervanEmad/NEAI-Connect/releases/download/v1.1.0/NEAI-Connect-Setup.exe.sha256) · [Installation Guide](#installation--pairing) · [System Requirements](#system-requirements) · [Official NEAI Website](https://neai.link)

</div>

---

> **Proprietary Software Notice:** NEAI Connect is free-to-download, **closed-source proprietary software** owned by Nichervan Emad (NEAI). No GitHub account is required to download. This repository is the official public release channel for verified Windows binaries, checksums, and documentation. See [LICENSE.txt](LICENSE.txt) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

---

## Quick Start (3 Simple Steps)

1. **Download:** Click **[Download NEAI Connect for Windows](https://github.com/NichervanEmad/NEAI-Connect/releases/download/v1.1.0/NEAI-Connect-Setup.exe)** above to save `NEAI-Connect-Setup.exe`.
2. **Install:** Run `NEAI-Connect-Setup.exe` as a standard Windows user (no Administrator privileges needed). If Windows SmartScreen appears for this unsigned binary, verify the `SHA-256` hash below first, then select **More info → Run anyway**.
3. **Pair with NEAI:** Launch **NEAI Connect**, click **Pair**, and enter the 8-character code on **[neai.link/connect](https://neai.link/connect)**.

---

## Screenshots

| Dark Theme (English) | Light Theme (Multilingual EN / AR / KU) |
| :---: | :---: |
| ![NEAI Connect Dark Theme](assets/neai-connect-dark.png) | ![NEAI Connect Light Theme](assets/neai-connect-light.png) |

---

## Official Release & Checksum Verification

- **Latest Release:** [`v1.1.0` on GitHub Releases](https://github.com/NichervanEmad/NEAI-Connect/releases/tag/v1.1.0)
- **Windows Installer:** [`NEAI-Connect-Setup.exe`](https://github.com/NichervanEmad/NEAI-Connect/releases/download/v1.1.0/NEAI-Connect-Setup.exe) (`33,090,048` bytes / `31.6 MB`)
- **Checksum File:** [`NEAI-Connect-Setup.exe.sha256`](https://github.com/NichervanEmad/NEAI-Connect/releases/download/v1.1.0/NEAI-Connect-Setup.exe.sha256)
- **Expected `SHA-256`:**
  ```text
  50c91b83b861b26b8e39feb843956bb9355b48b5b8c096afb535d84542ba099a
  ```

### Verify the Download in PowerShell (Recommended)

Before running the installer, confirm its `SHA-256` hash matches the official release:

```powershell
Get-FileHash .\NEAI-Connect-Setup.exe -Algorithm SHA256
```

### Windows SmartScreen Notice (Unsigned Binary)

`NEAI-Connect-Setup.exe` (`v1.1.0`) is currently **unsigned** (no Authenticode code-signing certificate is attached yet). Because it is a new unsigned executable, Windows Defender SmartScreen may display *"Windows protected your PC."*

1. Always verify the `SHA-256` checksum above against the official GitHub Release first.
2. Only after confirming an exact hash match, click **More info → Run anyway** to launch the setup wizard.

---

## System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit / x64)
- **User Account:** Standard (non-Administrator) Windows user account — installs per-user under `%LOCALAPPDATA%\NEAI\Connect`
- **Runtime:** Self-contained (no separate Python or dependency installation required)
- **Network:** Outbound HTTPS / WSS access to `https://neai.link` (`wss://neai.link/connect/ws`) — no inbound firewall ports required
- **NEAI Account:** Active account on [https://neai.link](https://neai.link)
- **Interface Languages:** English, Arabic (`العربية`, RTL), and Kurdish Sorani (`کوردی`, RTL)

---

## Supported Local Desktop Integrations

NEAI Connect integrates with supported applications already installed on your PC. **Third-party applications are not bundled or automatically downloaded.**

| Application | Expected Version / Binary | Key Capabilities |
| :--- | :--- | :--- |
| **Blender** | Installed Windows x64 (`Blender Foundation\Blender *\blender.exe`, tested with 5.x) | 3D primitives, transforms, materials, lighting, camera, `.stl`/`.obj` import, `.blend` saving, preview & Cycles render |
| **Godot** | Verified portable Windows x64 `Godot_v4.7.1-stable_win64.exe` (exact SHA-256 verified) | 2D projects, scenes, nodes, physics/UI, sandboxed GDScript, headless validation, local game preview |
| **KiCad** | Installed Windows x64 (`KiCad\*\bin\kicad-cli.exe`, tested with 10.x) | Native `.kicad_pro`/`.kicad_sch`/`.kicad_pcb` projects, symbols, pin wiring, nets, tracks, ERC/DRC, PDF export |
| **BIMCraft** | Verified portable Windows x64 `bimcraft-cli.exe` (`0.9.0`, exact SHA-256 verified) | Architectural models, rooms, walls, floors, roofs, doors, windows, `.bimcraft` saving, IFC export, 3D/plan renders |
| **Odoo** | Odoo 17 JSON-RPC (HTTPS for external servers; `http://localhost:<port>` allowed for local loopback) | Authenticated search, read, create, update, and JSON export across supported ERP models |
| **Arduino** | Installed Windows x64 `arduino-cli.exe` | Sketch & project creation, board/serial-port selection, compilation, firmware upload, serial monitoring |

*Verified official upstream archive hashes for portable binaries:*
- **Godot 4.7.1-stable** (`Godot_v4.7.1-stable_win64.exe`): `323f9c4cc5db674e98815cdd8e69da007d5efc779abedc8c0e42883b7fdea12a`
- **BIMCraft 0.9.0** (`bimcraft-cli.exe`): `90b76b0a8c79ebf35ba4a28f1901c67d2a7292c3659ea75e7657c12f9b5bf13e`

---

## Installation & Pairing

1. **Install:** Run `NEAI-Connect-Setup.exe` as a standard (non-admin) Windows user. Choose whether to create a Desktop shortcut and click **Install**.
2. **Launch:** Open **NEAI Connect** from the Start Menu or Desktop shortcut (launches automatically after setup if checked).
3. **Pair Device:**
   - Click **Pair** in NEAI Connect to display your 8-character pairing code (`XXXX-XXXX`) and cryptographic key fingerprint.
   - Sign in to [https://neai.link/connect](https://neai.link/connect), enter the pairing code, verify the key fingerprint matches, and confirm the account prompt in NEAI Connect.
4. **Configure Applications:**
   - Open the **Applications** tab in NEAI Connect.
   - For desktop tools (Blender, Godot, KiCad, BIMCraft, Arduino), verify or select the local `.exe` and click **Set up** to choose a dedicated local NTFS project folder.
   - For Odoo, click **Set up** and enter your HTTPS server URL (or `http://localhost:8069`), database name, login, and password/API key (stored encrypted in Windows Credential Manager via DPAPI).
   - Configured projects sync automatically with [https://neai.link/connect](https://neai.link/connect).
5. **Control & Revoke Anytime:**
   - Use **Pause**, **Disconnect**, or **Unpair** in NEAI Connect (or disable individual projects / unpair the device at [https://neai.link/connect](https://neai.link/connect)).
   - Optional **Start with Windows** (disabled by default) and **System Tray** controls are available under **Settings**.

---

## Uninstallation

Remove NEAI Connect cleanly through standard Windows settings:
- Open **Windows Settings → Apps → Installed apps → NEAI Connect → Uninstall** (or run `%LOCALAPPDATA%\NEAI\NEAI-Connect-Uninstall.exe --remove`).
- Uninstallation stops running NEAI Connect processes, clears any startup entry, removes Start Menu and Desktop shortcuts, and removes `%LOCALAPPDATA%\NEAI\Connect` while preserving your local project folders.

---

## Troubleshooting

- **"Run NEAI Connect Setup as a standard (non-administrator) Windows x64 user":** Do not right-click *Run as administrator*. NEAI Connect intentionally runs without admin privileges.
- **Connection shows Offline / Retrying:** Confirm internet access to `https://neai.link` (`wss://neai.link/connect/ws`) and that no firewall or proxy intercepts TLS WebSockets.
- **Application shows "Not detected" or "Untrusted executable":**
  - Verify the application is installed in a standard fixed NTFS drive path (network shares and symlinks/junctions are blocked for security).
  - For **Godot** and **BIMCraft**, use the exact verified Windows x64 binary listed in the Supported Integrations table above.
- **Odoo connection rejected:** External Odoo hosts strictly require `https://`. Plain `http://` is accepted only for local loopback (`localhost`, `127.0.0.1`, `::1`).
- **Device lost or reinstalled:** Open [https://neai.link/connect](https://neai.link/connect) and click **Unpair** to immediately revoke the old device key.

---

## Security, Privacy & Third-Party Notices

- **Security Architecture & Reporting:** See [SECURITY.md](SECURITY.md).
- **Proprietary License:** See [LICENSE.txt](LICENSE.txt).
- **Third-Party Licenses & LGPL v3.0 Notices:** NEAI Connect dynamically links unmodified Qt 6, PySide6 Essentials (`6.12.1`), and shiboken6 (`6.12.1`) under **GNU LGPL v3.0**, alongside CPython `3.13.15` and other open-source packages. Full license texts and source-code offers are provided in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and [licenses/](licenses/).
- **Changelog:** See [CHANGELOG.md](CHANGELOG.md).

**Contact:** Nichervan Emad — `nichervan_emad@neai.link` — [https://neai.link](https://neai.link)
