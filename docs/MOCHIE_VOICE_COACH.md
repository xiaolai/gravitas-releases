# Mochie Voice Coach — Example Sidecar Plugin for Gravitas

[**Mochie Language Coach**](https://github.com/xiaolai/mochie-language-coach) is the official reference sidecar plugin for **Gravitas**. It runs live right beside your chat in Gravitas's right-hand Sidecar pane (and on mobile companions via `/sidecars/mochie/`), turning your daily AI conversations into real-time English coaching and live voice shadowing.

---

## 1. What Mochie Does Inside Gravitas

- **Two-Sided Coaching Feed:** Refines your English prompts into natural, idiomatic phrasing (with grammar notes, STT artifact detection, and native audio) and voices concise summaries of assistant replies.
- **Prosody & Pitch Cues:** Interactive pitch contour strip, phrasing pauses, and long-vowel highlights synchronized with playback.
- **Live Voice Shadowing & Duplex Speaking Practice:** Practice speaking directly inside the sidecar pane with real-time multimodal audio feedback (when a Gemini developer API key is configured).
- **Dashboard Status Card:** Publishes live coached turn counts and highlights to Gravitas's status card bar (`GET /api/status-card`).

---

## 2. Install `ffmpeg` (Recommended / Required for Full Audio Processing)

Install **`ffmpeg`** via Homebrew before enabling Mochie:

```bash
brew install ffmpeg
ffmpeg -version | head -n 1
```

**Why `ffmpeg` matters:**
- Compresses Gemini PCM audio output into lightweight MP3 clips for fast replay across macOS and mobile companions.
- Enables audio format conversion and offline macOS `say` TTS fallback when cloud TTS is unavailable.
- Prevents audio-processing warnings during voice shadowing and clip coaching.

---

## 3. Install & Enable Mochie in Gravitas

Install directly from GitHub in one command:

```bash
gravitas plugin install https://github.com/xiaolai/mochie-language-coach
```

*(Pass `--yes` in non-interactive shells after reviewing the plugin's declared sidecar capabilities.)*

Restart or refresh sidecars if needed, then click the **Mochie** icon in Gravitas's right-hand sidecar bar.

---

## 4. Configure Developer API Keys (Important for Subscription Users!)

> **Google AI Pro/Ultra & ChatGPT Plus/Pro users:** Consumer web subscriptions do **not** provide programmatic developer API keys. You need a developer API key from **Google AI Studio** and/or **OpenAI Platform** (see **[`docs/SETUP.md#22-important-for-pro--ultra-subscribers-acquiring-developer-api-keys`](SETUP.md#22-important-for-pro--ultra-subscribers-acquiring-developer-api-keys)** for exact step-by-step instructions).

1. Open the **Mochie** sidecar pane in Gravitas.
2. Click the **`⚙`** gear icon in the top-right header.
3. Paste at least one developer key and click **Save Keys**:
   - **Gemini API Key** (`https://aistudio.google.com/apikey`) — unlocks **all features**, including multimodal voice clip coaching and **Live Speaking Practice** (duplex mic).
   - **OpenAI API Key** (`https://platform.openai.com/api-keys`) — unlocks text coaching, reply summaries, OpenAI TTS, and automatic failover when Gemini is rate-limited (`429`).
4. Choose your **Native Language** (or leave `Auto-detect`) and customize display labels.

Keys are stored locally with `0600` permissions in Mochie's local data directory and never sent anywhere except your chosen provider API.

### Feature Matrix by Key

| Feature | Gemini Key | OpenAI Key Only | Both Keys (Recommended) |
| :--- | :---: | :---: | :---: |
| Prompt coaching & reply summaries | Yes | Yes | Yes (with failover) |
| Cloud TTS audio playback | Gemini TTS | OpenAI TTS | Gemini + OpenAI failover |
| Voice clip pronunciation coaching | Multimodal audio | Transcript fallback | Multimodal + failover |
| Live Voice Shadowing / Duplex Mic | Enabled | Disabled | Enabled |

---

## 5. Using Live Voice Shadowing

1. Open the **Mochie** pane in Gravitas's split view alongside your main chat.
2. Click **Play** on any coached sentence to hear native prosody while following the pitch contour and long-vowel highlights.
3. Click the **Microphone** button in the Mochie composer to shadow the phrase or start a Live Speaking Practice turn (grant **Microphone** permission to `Gravitas.app` when macOS prompts).
4. Review instant pronunciation and phrasing notes right inside the sidecar without leaving your main engineering session.

---

## 6. Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **"Missing API key" or `401 Unauthorized`** | Confirm you pasted a **developer API key** from [Google AI Studio](https://aistudio.google.com/apikey) (`AIza...`) or [OpenAI Platform](https://platform.openai.com/api-keys) (`sk-...`) — not a consumer subscription token — and that API billing is enabled on the account. |
| **Audio clips won't play or fail to compress** | Install `ffmpeg` (`brew install ffmpeg`) and confirm `/opt/homebrew/bin/ffmpeg` is on `PATH`, then restart Gravitas. |
| **Microphone button doesn't capture audio** | Check *System Settings → Privacy & Security → Microphone* and ensure **Gravitas** is toggled ON. |
| **Live Speaking Practice is disabled** | Live duplex voice requires a **Gemini API Key** (OpenAI-only mode gracefully disables duplex mic while keeping text coaching and TTS active). |
| **Sidecar shows blank or unreachable on mobile** | Verify the Mac host daemon is bound to `0.0.0.0:8787` (`gravitas status`) and reachable over LAN/Tailscale. |
