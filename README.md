# Aether

**Version 1.0.0** · Windows desktop AI chat workspace · Portable (no installer)

Aether is a closed-source, single-window AI workspace for Windows. It brings your provider sessions into one native desktop app with a liquid-glass interface and a live ASCII koi pond backdrop.

---

## Quick start

1. Double-click **`aether.exe`**.
2. Open **Settings** (bottom-left of the sidebar) to connect provider accounts and configure permission mode, MCP servers, and other options.
3. Start a new conversation and pick a model.

No installation is required. Keep `aether.exe` and `WebView2Loader.dll` in the same folder; everything else in this directory is documentation, icons, and license notices.

---

## What's in this folder

| Path | Description |
| --- | --- |
| `aether.exe` | The application. |
| `WebView2Loader.dll` | Microsoft Edge WebView2 loader (required runtime component). |
| `README.md` | This file. |
| `CHANGELOG.md` | Release notes and version history. |
| `LICENSE.txt` | Proprietary license for Aether. |
| `THIRD-PARTY-NOTICES.md` | Attribution for open-source components bundled in the app. |
| `VERSION` | Plain-text version string. |
| `docs/` | User guide and screenshots. |
| `resources/` | App icons and logo. |
| `licenses/` | License texts for third-party components. |

---

## Requirements

- Windows 10 (Version 2004 or later) or Windows 11, 64-bit.
- Microsoft Edge **WebView2 Runtime** (preinstalled on Windows 11 and most up-to-date Windows 10 machines). If Aether does not start, install the Evergreen WebView2 Runtime from Microsoft: <https://developer.microsoft.com/microsoft-edge/webview2/>.
- An internet connection and an active web session for at least one supported provider.

---

## Features

- **Liquid-glass interface** — translucent, blurred panels floating over a dark neutral ground.
- **Animated koi pond background** — a live ASCII koi scene that keeps its layout and motion when the window is resized.
- **Multiple providers in one place** — Gemini, Claude, ChatGPT, DeepSeek, Grok, Kimi, and Merkium web sessions, plus **Aether Auto** routing.
- **Universal Markdown rendering** — headings, lists, task lists, tables, blockquotes, footnotes, images, KaTeX math, and code blocks with copy/download buttons and full syntax highlighting across 192 languages.
- **Streaming replies** — responses render as they arrive, with real Stop cancellation.
- **Session compaction** — long conversations are summarized into point-wise checkpoints while preserving context.
- **Agent missions** — objective, status, steps, checkpoints, and a project-files browser with preview pane.
- **Files & commands** — file-change rows with diffs, command rows with exit codes, and background command notifications.
- **MCP auto-connect** — connect Model Context Protocol servers and see their status inline.
- **Integrated terminal** — a separate terminal window toggled from the sidebar.
- **Permission modes** — guard rails from read-only/plan modes up to full access.

See `docs/USER-GUIDE.md` for a tour of the interface.

---

## Privacy & data

Aether runs locally on your computer. Conversations, settings, and session metadata are stored in your Windows user profile. Provider authentication and chat requests go directly from the embedded browser to the provider websites — Aether has no telemetry and does not operate a backend service. Your use of each provider is governed by that provider's terms.

---

## Closed source

Aether is proprietary software. This folder contains the compiled application, documentation, and assets only. No source code is included. See `LICENSE.txt`.

---

## Troubleshooting

| Problem | What to try |
| --- | --- |
| App does not launch | Confirm Windows 10 2004+/Windows 11 x64 and install the WebView2 Runtime. |
| Blank or partially rendered window | Close Aether, end any remaining `aether.exe` process in Task Manager, and launch it again. |
| Provider says sign-in required | Open **Settings → Web Sessions** and sign in to that provider. |
| Background looks too busy or not visible enough | It is purely decorative and runs at low opacity; it pauses when the window is minimized and respects reduced-motion settings. |
| A provider page changed and replies stop | Provider websites update frequently; check for a newer Aether release. |

Copyright © 2026 Aether. All rights reserved.
Also, I am NOT Affiliated with any of these AI's.
