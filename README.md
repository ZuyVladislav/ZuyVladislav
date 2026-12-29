# Vladislav Zyuzin

**AI-Native Systems & Full-Stack Engineer**, building production software, engineering platforms, native Rust engines, Linux/network infrastructure, and autonomous workflows (Rust, Python, TypeScript, C, C#).

[![Portfolio](https://img.shields.io/badge/Portfolio-vladislav--it.com-0f172a?style=for-the-badge)](https://vladislav-it.com)
[![Telegram](https://img.shields.io/badge/Telegram-@vdzyuzin-26A5E4?style=for-the-badge)](https://t.me/vdzyuzin)

[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/ZuyVladislav/badge.svg)](https://hub.xerj.org/contributors/ZuyVladislav)

## Flagship Projects

| Project | Description | Stack |
| --- | --- | --- |
| [**OxDocx**](https://github.com/ZuyVladislav/oxdocx) | Native headless Rust DOCX (OOXML) to PDF & PDF/A-2b layout engine aiming for Microsoft Word fidelity with zero Office, zero LibreOffice, and zero proprietary fonts | Rust, OOXML, PDF/A-2b |
| [**OpenCAM**](https://github.com/ZuyVladislav/OpenCAM) | Open-source turning, milling & mill-turn (C-axis) CNC CAM platform with CAD import, toolpath planning, G-code generation, and 3D viewport simulation | Python, OpenCASCADE, OpenCAMLib, Clipper2, Three.js |
| [**OpenMath**](https://github.com/ZuyVladislav/OpenMath) | Open-source engineering calculation notebook compatible with PTC Mathcad Prime (`.mcdx`), featuring a 2D WYSIWYG canvas, physical units, symbolic/numeric solving, PDF/DOCX (OMML) export, and batch variant generation | Python, Pint, SymPy/SciPy, OMML |

## Focus Areas

- **Engineering & Document Platforms** — native layout engines, CAD/CAM geometry pipelines, unit-aware calculation notebooks, and automated report generation.
- **Developer & AI Tooling** — MCP Apps (`SEP-1865`), local desktop/document bridges, structured LLM pipelines, and reproducible verification harnesses.
- **Systems & Networking** — Rust native engines, Linux/OpenWrt drivers, zero-downtime deployments, WireGuard/IPsec overlays, and self-hosted infrastructure.
- **Full-Stack Product Delivery** — web platforms, ERP/CRM integrations, Telegram bots, and cross-platform apps (case studies at [vladislav-it.com](https://vladislav-it.com)).

## More Open Source Projects

| Repository | What it does | Stack |
| --- | --- | --- |
| [macless-build](https://github.com/ZuyVladislav/macless-build) | Cross-compile and package native iOS (`.ipa`) and macOS (`.app`) SwiftUI apps on Windows via WSL2 + Swift 6 + xtool | Python, Swift, WSL2 |
| [jz08c-v50-openwrt](https://github.com/ZuyVladislav/jz08c-v50-openwrt) | Linux 6.12 SPI4 display driver (`ST7735S`), native `/dev/fb0` daemon, and fail-closed `nftables` kill-switch for MSM8916 4G routers | C, Linux Kernel, OpenWrt |
| [docpane-mcp](https://github.com/ZuyVladislav/docpane-mcp) & [videopane-mcp](https://github.com/ZuyVladislav/videopane-mcp) | Cross-platform MCP Apps (`SEP-1865`) for live local Office document editing and FFmpeg/HLS side-pane video playback | Node.js, C++17, Python, FFmpeg |
| [sysai-autopilot](https://github.com/ZuyVladislav/sysai-autopilot) | Read-only-first remote ops assistant with Rust agent, OCR, privacy redactor, Ed25519 policy gate, and Telegram HITL | Rust, Python, MCP |
| [antigravity-ru-localizer](https://github.com/ZuyVladislav/antigravity-ru-localizer) | Static Russian UI localization for Google Antigravity with SHA-256 verified installers and rollback | JavaScript, PowerShell, Bash |
| [kinlens](https://github.com/ZuyVladislav/kinlens) | Local offline hybrid photo & video search (SigLIP 2, ArcFace, OCR, GPS) with a native Rust core | Rust, Python, ONNX |

## Doctoral Research (Network Security)

Open-source prototypes and EVE-NG experiment harnesses for routed IPsec/WireGuard control-plane overlays (`A -> X1 -> X2 -> B` with direct encrypted data-plane forwarding):

- [Adaptive-Secure-Overlay/adaptive-ipsec-overlay](https://github.com/Adaptive-Secure-Overlay/adaptive-ipsec-overlay) — routed IPsec/IKE control-plane core and multi-OS clients (Python, Rust JNI, Kotlin, C#, Linux/OpenWrt/RouterOS).
- [Adaptive-Secure-Overlay/adaptive-wireguard-overlay](https://github.com/Adaptive-Secure-Overlay/adaptive-wireguard-overlay) — routed WireGuard handshake overlay with Ed25519 trust registry.
- [Adaptive-Secure-Overlay/adaptive-overlay-experiments](https://github.com/Adaptive-Secure-Overlay/adaptive-overlay-experiments) — reproducible EVE-NG topologies and benchmarks.
