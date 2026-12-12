# Vladislav Zyuzin

**AI Full-Stack & Systems Engineer** — production AI workflows, document & business automation, Linux/network infrastructure, and systems engineering (Python, TypeScript/React, Rust, Kotlin, C#).

[![Portfolio](https://img.shields.io/badge/Portfolio-vladislav--it.com-0f172a?style=for-the-badge)](https://vladislav-it.com)
[![Telegram](https://img.shields.io/badge/Telegram-@vdzyuzin-26A5E4?style=for-the-badge)](https://t.me/vdzyuzin)
[![Adaptive Secure Overlay](https://img.shields.io/badge/Org-Adaptive--Secure--Overlay-166534?style=for-the-badge)](https://github.com/Adaptive-Secure-Overlay)

[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/ZuyVladislav/badge.svg)](https://hub.xerj.org/contributors/ZuyVladislav)

## Focus Areas

- **AI Workflows & Document Automation** — structured LLM pipelines, tool calling, RAG, automated DOCX/PDF/XLSX/PPTX formatting & validation (`Doc Autopilot`, FastAPI, Pydantic, Typst).
- **Full-Stack & Product Engineering** — web platforms, CRM/analytics integrations, Telegram bots, mobile & desktop clients (`Python`, `TS/React`, `Kotlin`, `C#/.NET`, `Swift`).
- **Systems & Infrastructure** — zero-downtime Linux deployments, Nginx TLS, PostgreSQL backups, Docker Compose, VictoriaMetrics/Grafana monitoring, and **Rust** native modules (JNI/NDK crypto core & cross-platform tooling).

Selected commercial systems and production case studies are showcased at [vladislav-it.com](https://vladislav-it.com).

## Core Engineering & Open Source

| Repository | Focus | Stack |
| --- | --- | --- |
| [sysai-autopilot](https://github.com/ZuyVladislav/sysai-autopilot) | Zero-shell, Read-Only First AI Ops & Remote GUI technician (Rust agent, Live Win32/WinRT OCR + RustDesk/AnyDesk, `VisualPrivacyRedactor`, Ed25519 Policy-Gate, Telegram HITL, MCP server) | Rust, Python, Ed25519, MCP, Telegram |
| [docpane-mcp](https://github.com/ZuyVladislav/docpane-mcp) | Cross-platform MCP & MCP App (`SEP-1865`) file viewer and live desktop editor bridge for local `.docx`, `.doc`, `.xlsx`, and `.pptx` via native Office COM / LibreOffice UNO | Node.js, C++17 / Win32 COM, Python UNO, MCP Apps |
| [videopane-mcp](https://github.com/ZuyVladislav/videopane-mcp) | Side-pane video player MCP App (`SEP-1865`) for `.avi`, `.mkv`, `.wmv`, `.mov`, `.ts`, and `.mp4` with instant-start HLS transcoding & `HTTP 206` Range streaming | Node.js, FFmpeg, HLS.js, MCP Apps |
| [ai-workspace-blueprint](https://github.com/ZuyVladislav/ai-workspace-blueprint) | Context budgets (`<= 12 KB`), idempotent `ActionLedger`, non-destructive archival & fail-closed `pre-push` guard for multi-agent workflows | Python, Node.js, JSON Schema, Git Hooks |
| [kinlens](https://github.com/ZuyVladislav/kinlens) | Local offline hybrid photo & video search (SigLIP 2, ArcFace 512d, WinRT OCR, local VLM captions, GPS map, auto social graph) with native Rust core | Rust, Python, ONNX, Axum, XERJ |
| [macless-build](https://github.com/ZuyVladislav/macless-build) | Cross-compile & package native iOS (`.ipa`) and macOS (`.app` ARM64/x86_64) SwiftUI apps on Windows via WSL2 + Swift 6 + xtool (zero Mac required) | Python, Swift, WSL2, Bash, PowerShell |
| [jz08c-v50-openwrt](https://github.com/ZuyVladislav/jz08c-v50-openwrt) | Linux 6.12 SPI4 display driver (`ST7735S wx144`), native `/dev/fb0` FreeType status daemon, fail-closed `nftables` kill-switch & USB route guard for Qualcomm MSM8916 pocket 4G routers | C, Linux Kernel / DTS, OpenWrt, nftables, PowerShell |
| [typst-gost-thesis](https://github.com/ZuyVladislav/typst-gost-thesis) | Clean open-source Typst templates for Russian dissertations (GOST R 7.0.11 / 7.32) and scientific articles with bundled GOST R 7.0.5 CSL | Typst, CSL, BibTeX, GitHub Actions |
| [antigravity-ru-localizer](https://github.com/ZuyVladislav/antigravity-ru-localizer) | Local static Russian UI localizer for Google Antigravity with one-command SHA-256 verified installers for Windows, macOS, and Linux | JavaScript, Node.js, PowerShell, Bash, CI |
| [defense-copilot](https://github.com/ZuyVladislav/defense-copilot) | Local Windows dissertation defense assistant with streaming ASR (`faster-whisper`), native Telemost audio/window bridge, and second-screen UI | Python, C# / .NET, PowerShell |
| [ai-workflow-backend](https://github.com/ZuyVladislav/ai-workflow-backend) | Production template for structured LLM workflows, PII masking, idempotent jobs, and CI | Python, FastAPI, Pydantic, PostgreSQL, Docker |
| [ha-infra-blueprint](https://github.com/ZuyVladislav/ha-infra-blueprint) | Zero-downtime atomic symlink releases with rollback trap, WireGuard mesh audit, Nginx TLS, and PG backups | Bash, Python, Nginx, WireGuard, PostgreSQL |
| [peernet-calc](https://github.com/ZuyVladislav/peernet-calc) | Cross-platform analytical calculator & Monte Carlo simulator for P2P, Tor/I2P, and multi-hop overlay VPN metrics | Rust, egui, WebAssembly |

---

## Adaptive Secure Overlay — Research & Open Networking Lab

[![Adaptive Secure Overlay](assets/adaptive-secure-overlay-banner.png)](https://github.com/Adaptive-Secure-Overlay/adaptive-ipsec-overlay)

Open-source doctoral research ecosystem exploring routed control-plane establishment through intermediate overlay nodes (`A -> X1 -> X2 -> B`) with direct encrypted data-plane forwarding between endpoints once security associations are established.

### Public Research Repositories

| Repository | Scope | Stack |
| --- | --- | --- |
| [Adaptive-Secure-Overlay/adaptive-ipsec-overlay](https://github.com/Adaptive-Secure-Overlay/adaptive-ipsec-overlay) | Unified IPsec/IKE routed control-plane core (`universal_cascade`, Ed25519 signed trust registry, unit tests) and per-OS implementations (`Linux`, `OpenWRT`, `RouterOS 7`, `Android Rust JNI`, `Windows C#`) | Python, Rust (JNI/NDK), Kotlin, C# / .NET, strongSwan, nftables |
| [Adaptive-Secure-Overlay/adaptive-wireguard-overlay](https://github.com/Adaptive-Secure-Overlay/adaptive-wireguard-overlay) | Routed WireGuard handshake overlay (`v0.2.0`), Ed25519 SSHSIG trust registry, and MCC E2E authentication & privacy tracks | Python, WireGuard, Ed25519 |
| [Adaptive-Secure-Overlay/adaptive-overlay-experiments](https://github.com/Adaptive-Secure-Overlay/adaptive-overlay-experiments) | Reproducible EVE-NG test harnesses, cascade/threshold datasets, MCC masking schedules, and memory admission audits | Python, EVE-NG, CSV/JSON benchmarks |
