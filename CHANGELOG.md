# Changelog

All notable public releases of **NEAI Connect** are documented in this file.

## [1.1.0] — 2026-12-23

Initial public Windows x64 release of **NEAI Connect** for **NEAI v1.1** (`https://neai.link`).

### Added
- Standalone per-user Windows 10 / 11 x64 installer (`NEAI-Connect-Setup.exe`) requiring no administrator privileges and no separate Python installation.
- Graphical desktop companion supporting **English**, **Arabic (RTL)**, and **Kurdish Sorani (RTL)** interfaces with Dark, Gold, and Light themes.
- Device pairing and authenticated WebSocket bridge (`wss://neai.link/connect/ws`) using Ed25519 device keys stored with Windows Credential Manager + DPAPI.
- Persistent per-application workspace setup, automatic tool authorization upon setup, and instant pause, disable, disconnect, or unpair controls.
- System Tray operation and optional Windows sign-in startup (disabled by default).
- Six supported local desktop integrations:
  - **Blender** (3D scene creation, objects, transforms, materials, lighting, camera, asset import, saving, preview/render)
  - **Godot** (`4.7.1-stable` verified portable Windows x64 binary — 2D project, scenes, nodes, sandboxed GDScript, headless validation, preview)
  - **KiCad** (`10.x` CLI — native `.kicad_pro`/`.kicad_sch`/`.kicad_pcb` creation, components, pin wiring, nets, tracks, ERC/DRC, PDF export)
  - **BIMCraft** (`0.9.0` verified portable Windows x64 CLI — architectural models, rooms, walls, floors, roofs, doors, windows, `.bimcraft` saving, IFC export)
  - **Odoo** (`17.x` JSON-RPC over HTTPS for external servers or local loopback HTTP — search, read, create, update, JSON export)
  - **Arduino** (`arduino-cli` — sketch/project generation, board/port selection, compilation, upload, serial monitoring)
- Native Windows x64 compiled application modules, bundled LGPL v3.0 / GPL v3.0 / third-party notices, and published `SHA-256` checksums (`NEAI-Connect-Setup.exe.sha256`).

### Security & Packaging Notes
- Binary installer is currently unsigned (Authenticode code signing is planned for a future release); verify the `SHA-256` checksum before running.
- Zero server credentials, backend source code, or user data are bundled in the installer.
