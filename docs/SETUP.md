# Gravitas Setup Runbook (Human & AI-Agent Ready)

This runbook is written so a human developer **or** an AI coding agent (`agy`, `codex`, `claude`, `grok`) can install, configure, and verify a complete **Gravitas** workspace on macOS from start to finish.

> **Instructions for AI Agents Executing This Guide:**
> 1. Run every idempotent CLI command autonomously and check exit codes before advancing.
> 2. **Pause and ask the user** only for interactive steps: macOS TCC / Firewall permission prompts, browser OAuth sign-in for `agy` / `codex` accounts, scanning mobile QR codes, and pasting personal developer API keys (`GEMINI_API_KEY` / `OPENAI_API_KEY`).
> 3. **Never** echo, log, or commit `~/.config/gravitas/token`, API keys, `.env` files, or private Tailnet IPs into git repositories.
> 4. **Host platform:** Gravitas is **macOS-native first** (macOS 26/27). Windows and Linux hosts are not officially supported.

---

## 1. Installation & macOS Permissions

### 1.1 Prerequisites

```bash
sw_vers
uname -m
command -v brew node python3 agy ffmpeg || true
```

- **macOS 26+** (macOS Tahoe / macOS 27 recommended)
- **Homebrew** (`brew`)
- **Primary CLI:** [`agy`](https://antigravity.google) (Antigravity CLI) on `PATH`
- **Plugin runtimes:** `node` 22+ and `python3` 3.10+ (for PCAK / Legion 13 & sidecars)
- **Audio tooling:** `ffmpeg` (`brew install ffmpeg`) for Voice STT/TTS & Mochie Voice Coach

### 1.2 Install Gravitas

**Option A — Homebrew Cask (Recommended):**
```bash
brew install --cask xiaolai/tap/gravitas
brew install ffmpeg
gravitas version
```

**Option B — Direct Notarized DMG:**
1. Download `Gravitas-<version>.dmg` and `Gravitas-<version>.dmg.sha256` from [GitHub Releases](https://github.com/xiaolai/gravitas-releases/releases/latest).
2. Verify the checksum: `shasum -a 256 -c Gravitas-<version>.dmg.sha256`.
3. Drag **Gravitas.app** into `/Applications` and launch it.

### 1.3 Start the Host Daemon (`launchd`)

Choose loopback-only (Mac only) or LAN/Tailscale (required for mobile companions):

```bash
# Mac-only (default, loopback-only):
gravitas install-launchagent --host 127.0.0.1 --port 8787 --profile ~/Gravitas

# Mac + Mobile Remote over LAN / Tailscale (protected by 0600 bearer token):
gravitas install-launchagent --host 0.0.0.0 --port 8787 --profile ~/Gravitas
```

Verify daemon health:

```bash
curl -fsS http://127.0.0.1:8787/api/health
gravitas status
```

### 1.4 macOS TCC & Firewall Checks

Open `/Applications/Gravitas.app` (`open -a Gravitas`) and check **Settings → Host Daemon Permissions**:

1. **Workspace Folder Access (Files & Folders / Full Disk Access):** Required in *System Settings → Privacy & Security* when your repositories live under `~/Desktop`, `~/Documents`, or external volumes.
2. **Developer Tools:** Ensure Xcode Command Line Tools (`xcode-select --install`) are installed so `git`, `python3`, and build tools work smoothly.
3. **Local Network & macOS Firewall:** Allow `Gravitas.app` and `gravitas` in *System Settings → Network → Firewall* if you pair mobile devices over LAN or Tailscale.

---

## 2. `agy` / Gemini Accounts & Pro/Ultra Developer API Keys

### 2.1 Multiple Antigravity (`agy`) Accounts

Gravitas stores multiple `agy` OAuth slots securely in **macOS Keychain** (with non-secret slot metadata in `~/.config/gravitas/accounts.json`, mode `0600`):

1. Install and verify `agy` (`agy --version`).
2. In **Gravitas.app**, open **Settings → Antigravity Accounts** (or click the account badge in the TopBar).
3. Click **Add Account** and complete browser OAuth sign-in for each Google/AGY account.
4. Click **Check All** to inspect live **3P** and **Gemini** quota bars across all slots.
5. Click any account to switch — if a turn is already running, Gravitas performs an **instant drain-in-background switch** so active subagents finish cleanly while new turns route to the new account.

### 2.2 Important for Pro / Ultra Subscribers: Acquiring Developer API Keys

> **Read This First:** Consumer subscriptions — including **Google AI Pro / Ultra** (Gemini web app) and **ChatGPT Plus / Pro** — **do NOT include programmatic developer API keys**.
>
> Your `agy` / `codex` CLI login handles chat turns, while **Voice STT/TTS** (Tier 1 Gemini / Tier 2 OpenAI transcription & speech) and **Mochie Voice Coach** require a **developer API key** from Google AI Studio and/or OpenAI Platform.

#### Option A: Google AI Studio (`GEMINI_API_KEY` — Recommended for Tier 1 Voice & Mochie Live Practice)

1. Go to **[Google AI Studio API Keys](https://aistudio.google.com/apikey)** and sign in with your Google account.
2. Click **Create API key** (attach to a new or existing Google Cloud project).
3. *(Recommended for higher rate limits & Live Speaking Practice)* Click **Set up billing** on that project in Google Cloud Console — pay-as-you-go Gemini Flash/Audio usage typically costs pennies per day.
4. Copy the key (starts with `AIza...`) and paste it into:
   - **Gravitas → Settings → Voice → Gemini API Key** (for Voice STT/TTS), and/or
   - **Mochie Sidecar → `⚙` Settings → Gemini API Key** (for Voice Coach).

#### Option B: OpenAI Platform (`OPENAI_API_KEY` — Tier 2 Voice Failover & Mochie Coaching/TTS)

1. Go to **[OpenAI Platform API Keys](https://platform.openai.com/api-keys)** and sign in.
2. Open **Settings → Billing** and add a small prepaid credit balance (e.g., `$5`–`$10` — separate from ChatGPT Plus/Pro).
3. Click **Create new secret key**, copy it (starts with `sk-...`), and paste it into:
   - **Gravitas → Settings → Voice → OpenAI API Key**, and/or
   - **Mochie Sidecar → `⚙` Settings → OpenAI API Key**.

> **Storage & Safety:** Keys entered in Gravitas are saved locally with `0600` permissions (or in Apple Keychain), never sent to any developer server, and automatically redacted from logs. Without any API keys, Gravitas Voice still works offline using Apple On-Device Speech (Tier 3 fallback).

---

## 3. Multi-Engine Setup (`agy`, `codex`, `claude`, `grok`)

Gravitas auto-detects installed CLIs on `PATH` and lets you switch engines cleanly between turns with automatic redacted context handoff.

| Engine | Install | Authenticate | Recommended Role / Effort |
| :--- | :--- | :--- | :--- |
| **`agy`** *(default)* | [antigravity.google](https://antigravity.google) | `agy login` (or Settings → Antigravity Accounts) | Orchestrator & multi-account primary (`medium` effort for orchestrator, `high` for deep architecture/CTO) |
| **`codex`** | `npm i -g @openai/codex` or `brew install codex` | `codex login` | Lead implementation & cross-provider code audit (`high` effort for architecture/audit) |
| **`claude`** | `npm i -g @anthropic-ai/claude-code` | `claude login` | Optional secondary engine |
| **`grok`** | Install `grok` CLI on `PATH` | Follow CLI auth | Fast cross-provider audit & research |

Verify detected CLIs:

```bash
for bin in agy codex grok claude; do
  printf "%-8s -> %s\n" "$bin" "$(command -v "$bin" || echo 'not installed')"
done
```

### Enabling / Disabling Engines

To hide an installed CLI from Gravitas, add it to `disabled_engines` in `~/.config/gravitas/config.json` (mode `0600`) and restart the daemon:

```json
{
  "disabled_engines": ["claude"]
}
```

```bash
launchctl kickstart -k "gui/$(id -u)/com.lixiaolai.gravitas.daemon"
```

---

## 4. Workspace, Profile, Voice & Mobile Remote Pairing

### 4.1 Register Repositories (`~/Gravitas/projects.json`)

On first run, Gravitas scaffolds `~/Gravitas/` with `AGENTS.md`, `roster/*.md`, and `projects.json`. Register every repository you want your single-session team to manage:

```json
{
  "projects": {
    "backend": {
      "name": "Backend API",
      "aliases": ["api"],
      "local_path": "/Users/<your-username>/code/backend",
      "default_branch": "main",
      "description": "Core API service"
    }
  }
}
```

Tag messages with `#backend` in chat (or filter by `#` in the TopBar) to route work without switching chat sessions.

### 4.2 Profile, Avatars & Voice Settings

- **Profile & Avatars:** Open **Settings → Profile** to customize your Orchestrator name, user display name, and avatars.
- **Voice STT/TTS:** Open **Settings → Voice** to configure Hold-to-Talk Walkie-Talkie, Auto-Send on Voice Release, **Auto-Play TTS**, and **TTS Speed** (`0.75×`–`2.00×`).

![Gravitas macOS Settings showing Voice, Notifications, Default Model, and Auto-Updates](../assets/macos-settings-voice-updates.png)

### 4.3 Mobile Remote Pairing (LAN & Tailscale)

1. Confirm the daemon is listening on `0.0.0.0:8787`:
   ```bash
   lsof -nP -iTCP:8787 -sTCP:LISTEN
   ```
2. *(Recommended for off-LAN access)* Install [Tailscale](https://tailscale.com) on your Mac and phone/tablet, and verify reachability:
   ```bash
   TAILSCALE_IP="$(tailscale ip -4 | head -n 1)"
   curl -fsS "http://${TAILSCALE_IP}:8787/api/health"
   ```
3. In **Gravitas.app (macOS)**, open **Settings → Connection** to show the pairing QR code (or copy the pairing link).
4. In **Gravitas** on **iOS / iPadOS**, **Android**, or **HarmonyOS NEXT**, tap **Scan QR** (or **Paste Link**) to pair immediately. Never expose raw port `8787` directly to the public internet.

### 4.4 In-App Auto-Update

- **macOS:** Click **Gravitas → Check for Updates…** (or **Settings → Updates → Check Now**). Gravitas checks `xiaolai/gravitas-releases`, verifies the DMG SHA-256 and Apple TeamIdentifier signature, swaps `/Applications/Gravitas.app` atomically with rollback protection, and refreshes the local daemon helper.
- **Android:** Open **Settings → Updates** to download, SHA-256 verify, and install the latest signed APK.
- **iOS / iPadOS:** Updates ship through the Apple App Store (with an in-app version check in **Settings → Updates**).
