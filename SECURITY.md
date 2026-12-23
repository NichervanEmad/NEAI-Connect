# Security Policy

## Reporting a Security Vulnerability

If you discover a security vulnerability in **NEAI Connect** or the NEAI Connect pairing/bridge protocol, please report it privately rather than opening a public GitHub issue.

- **Email:** nichervan_emad@neai.link
- **Website:** https://neai.link

Please include:
1. A clear description of the issue and potential impact.
2. Steps to reproduce (using isolated test data/accounts).
3. Your Windows version and NEAI Connect version (`v1.1.0`).

We will acknowledge receipt and coordinate remediation before public disclosure.

---

## Security Architecture Summary

NEAI Connect is designed around strict least-privilege local boundaries:

- **Non-Administrator Execution:** Both `NEAI-Connect-Setup.exe` and the installed application refuse to run elevated as Administrator and install per-user under `%LOCALAPPDATA%\NEAI\Connect`.
- **Authenticated Transport:** Production builds connect exclusively over TLS (`wss://neai.link/connect/ws` and `https://neai.link/api/connect/files/...`) using platform certificate validation and rejecting cross-origin HTTP/WS redirects.
- **Cryptographic Device Identity:** Each paired workstation generates an Ed25519 keypair, verifies account ownership via a short-lived pairing code + key fingerprint confirmation, and stores private keys and per-project Odoo credentials encrypted via **Windows DPAPI** in **Windows Credential Manager**.
- **Workspace & Executable Pinning:** File operations require local fixed NTFS paths, block symbolic links / NTFS reparse points, pin directory handles during access, and enforce closed, strongly-typed action schemas. External tool executables are verified locally on your PC and never specified remotely from chat.
- **No Inbound Listening Ports:** NEAI Connect initiates outbound connections only and does not open any inbound network listening port.
- **Instant Revocation:** You can pause, disable any configured application, disconnect, or unpair a workstation at any time from either the desktop app or `https://neai.link/connect`.

---

## Verifying Installer Integrity

Always verify the official `SHA-256` checksum published alongside each GitHub Release before running `NEAI-Connect-Setup.exe`:

```powershell
Get-FileHash .\NEAI-Connect-Setup.exe -Algorithm SHA256
```

Compare the output against the official hash in `NEAI-Connect-Setup.exe.sha256` attached to the matching release at `https://github.com/NichervanEmad/NEAI-Connect/releases`.
