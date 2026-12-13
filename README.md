# Gravitas

**A native macOS Antigravity (`agy`) workspace & multi-engine AI team hub — with native iOS, iPadOS, Android, and HarmonyOS NEXT companions.**

Gravitas pairs a native SwiftUI/AppKit macOS client with a local Go host daemon (`gravitas`) so you can run **one continuous agentic team across all your repositories**, switch Antigravity accounts and AI engines without losing context, run live web sidecars right beside chat, and control everything securely from mobile over LAN or Tailscale.

> **For AI Agents:** Point your coding agent (`agy`, `codex`, `claude`, or `grok`) directly at **[`docs/SETUP.md`](docs/SETUP.md)** — a deterministic, step-by-step setup and verification runbook that installs Gravitas, configures LaunchAgent & permissions, wires multi-account & multi-engine CLIs, sets up `projects.json`, pairs mobile devices, and installs plugins.

---

## Documentation

| Guide | What You'll Find |
| :--- | :--- |
| **[Setup Runbook (Human & AI-Agent Ready)](docs/SETUP.md)** | Homebrew & DMG install, macOS TCC/Firewall checks, multi-account `agy` Keychain slots, **Pro/Ultra developer API key acquisition**, multi-engine setup (`codex`, `claude`, `grok`, `agy`), Voice STT/TTS, mobile QR pairing, and in-app Auto-Update |
| **[Legion 13 Agentic Team & Board](docs/LEGION_13.md)** | Single-session multi-project model, specialist roster (`Orchestrator / CTO / Lead Engineer / Fast Executor / Ops / Auditor`), Proof-Carrying Kernel (`pcak-plugin`), `.wt/` worktree isolation, and live Board sidecar |
| **[Mochie Voice Coach Sidecar](docs/MOCHIE_VOICE_COACH.md)** | Installing & running the flagship Mochie English Voice Coach plugin inside Gravitas, `ffmpeg` setup, Gemini/OpenAI developer API keys, live voice shadowing, and troubleshooting |
| **[Changelog](CHANGELOG.md)** | Public release history (`v0.3.3`, `v0.3.2`, `v0.3.1`, `v0.3.0`) |
| **[Privacy Policy](PRIVACY.md)** | Local-first privacy guarantees (zero telemetry, zero developer relays) |

---

## The 8 Pillars of Gravitas

1. **One Session, One Agentic Team, Unlimited Projects:** Stay in a single persistent Main Team conversation across all your repositories via `#project` tags and `projects.json` — plus `+ Clone` lanes and `Fresh Context` whenever a repo needs isolated scrollback.
2. **Mobile Remote over LAN & Tailscale:** Connect native **iOS / iPadOS**, **Android**, and **HarmonyOS NEXT** companion apps directly to your Mac host daemon over LAN or Tailscale using QR pairing and `0600` bearer tokens.
3. **Multiple Antigravity (`agy`) Accounts:** Store multiple `agy` OAuth slots in **macOS Keychain**, view live **3P & Gemini quotas** with **Check All**, and perform **instant drain-in-background switching** without interrupting running subagents.
4. **Multiple Agent Engines in One Workspace:** Run **`Antigravity` (`agy`)**, **`Codex` (`codex`)**, **`Grok` (`grok`)**, and **`Claude` (`claude`)** side by side and hand off cleanly between turns.
5. **Native Sidecars & Split-Pane Workspace:** Pin live HTML/JS plugins, task boards, embedded browsers, and terminals beside chat — automatically reverse-proxied under `/sidecars/<id>/` to mobile clients too.
6. **macOS-Native First:** Built natively in SwiftUI and AppKit for **macOS 26/27 Liquid Glass** with in-app **Auto-Update** (`Gravitas → Check for Updates…`). *(Windows and Linux hosts are not officially supported.)*
7. **Reference Agentic Team (`Legion 13` / `PCAK`):** Ships with the ready-to-install **`pcak-plugin-*.zip`** starter team featuring specialist roles, SQLite WAL task board, `.wt/task-<id>` git worktree isolation, and SHA-256 verification receipts. See **[`docs/LEGION_13.md`](docs/LEGION_13.md)**.
8. **Flagship Sidecar Plugin (`Mochie Voice Coach`):** Real-time two-sided English coaching, prosody & pitch cues, and full-duplex voice shadowing right inside Gravitas's right-hand sidecar pane. See **[`docs/MOCHIE_VOICE_COACH.md`](docs/MOCHIE_VOICE_COACH.md)**.

---

## Screenshots (Demo Workspace)

### Split Cockpit & Sidecar Board (iPadOS) & macOS Liquid Glass Settings
<table>
  <tr>
    <td width="50%"><img src="assets/ipad-split-cockpit.png" alt="Gravitas Split Cockpit showing Chat alongside a live Sidecar Board" /></td>
    <td width="50%"><img src="assets/macos-settings-voice-updates.png" alt="Gravitas macOS Settings showing Voice, Notifications, Default Model, and Auto-Updates" /></td>
  </tr>
</table>

### Mobile Companions (iPhone Voice-First Chat, QR Pairing & Android Dark Split)
<table>
  <tr>
    <td width="30%"><img src="assets/iphone-demo-chat.png" alt="Gravitas iPhone Demo Workspace with Tap-to-Talk voice dock" /></td>
    <td width="30%"><img src="assets/iphone-pairing-settings.png" alt="Gravitas iPhone Genie and LAN/Tailscale QR Pairing Settings" /></td>
    <td width="40%"><img src="assets/android-split-dark-settings.png" alt="Gravitas Android dark mode Split Settings with Genie and Connection pairing" /></td>
  </tr>
</table>

---

## Install

### macOS (Homebrew Cask — Recommended)

```bash
brew install --cask xiaolai/tap/gravitas
```

Installs the universal signed & Apple-notarized **`Gravitas.app`** into `/Applications` and links the bundled `gravitas` CLI onto your `PATH`. Supports automatic updates via `Gravitas → Check for Updates…` or `brew upgrade --cask gravitas`.

### Direct Downloads (`v0.3.3`)

- **macOS (Universal Signed & Notarized DMG):** [Download `Gravitas-0.3.3.dmg`](https://github.com/xiaolai/gravitas-releases/releases/latest)
- **Android (Signed APK):** [Download `Gravitas-0.3.3-android.apk`](https://github.com/xiaolai/gravitas-releases/releases/latest)
- **PCAK / Legion 13 Plugin Bundle:** [Download `pcak-plugin-0.3.3.zip`](https://github.com/xiaolai/gravitas-releases/releases/latest)
- **iOS & iPadOS:** Apple App Store *(link published once live — includes an offline Demo Workspace)*
- **Checksums:** Every release includes `.sha256` files and `SHA256SUMS.txt` on the [Releases page](https://github.com/xiaolai/gravitas-releases/releases/latest).

> **Why macOS ships via Homebrew & Notarized DMG:** Gravitas spawns your local AI CLIs (`agy`, `codex`, `grok`, `claude`), manages a local `launchd` host daemon, and coordinates macOS Keychain OAuth slots — capabilities disallowed inside the Mac App Store sandbox.

---

## Quick Start

1. **Install Gravitas & optional `ffmpeg`:**
   ```bash
   brew install --cask xiaolai/tap/gravitas
   brew install ffmpeg   # recommended for Voice STT/TTS & Mochie Voice Coach
   ```
2. **Start the local host daemon:**
   ```bash
   # Loopback-only (Mac only):
   gravitas install-launchagent --host 127.0.0.1 --port 8787 --profile ~/Gravitas

   # Or LAN / Tailscale (to pair iOS / Android / HarmonyOS companions):
   gravitas install-launchagent --host 0.0.0.0 --port 8787 --profile ~/Gravitas
   ```
3. **Launch Gravitas:**
   ```bash
   open -a Gravitas
   ```
4. **Follow [`docs/SETUP.md`](docs/SETUP.md)** (or hand it to your AI agent!) to wire your `projects.json`, multiple `agy` accounts, `codex`/`claude`/`grok` engines, developer API keys, mobile QR pairing, and plugins.

---

## Support & Issues

- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/xiaolai/gravitas-releases/issues)
- **Privacy Policy:** [`PRIVACY.md`](PRIVACY.md)
- **Release Retention:** This repository keeps the **2 most recent published releases** (preserving all git tags).
