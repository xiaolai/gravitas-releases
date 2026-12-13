# Changelog

All notable public releases of **Gravitas** are documented in this file.

## [0.3.3] - 2026-12-13

### Added
- **Zero-Symbol Direct-Render Inline Mini-Markdown Composer:** Upgraded the chat composer across macOS, iOS, Android, and HarmonyOS NEXT to render inline formatting (bold, italic, inline code, links, lists, and blockquotes) directly without raw syntax markers while preserving lossless Markdown serialization and IME safety.
- **Built-In Toggleable `mochie-voice-coach` Sidecar Plugin:** Bundled the first-party `mochie-voice-coach` sidecar plugin inside `Gravitas.app` with an opt-in disabled-by-default zero-overhead runtime gate.

### Fixed
- **ACP Permission-Race, Subagent Pill Filtering & `sessions.json` I/O:** Eliminated transient `session/prompt` permission-race rejections in bypass mode, filtered noisy subagent colon-ID tool pills from persisted turns (~82% `sessions.json` reduction), offloaded session persistence asynchronously, and rolled back pre-dispatch rejections cleanly.
- **ACP `session/prompt` Idle Watchdog Edge Cases:** Deferred premature 5-minute idle timeouts during active foreground parent tool calls and pending interactive permissions (still bounded by the 30-minute hard cap), kept the watchdog alive on pre-reply subagent updates without leaking subagent tool pills, and surfaced clear, calm user-facing timeout messages.

## [0.3.2] - 2026-12-13

### Fixed
- **Cross-Platform Auto-Update & Release Hardening:** Hardened macOS DMG/TeamIdentifier verification, staged app swap rollback, LaunchAgent helper refresh, iOS App Store version lookup, Android redirect allowlists + SHA-256 verification + `FileProvider` handoff, HarmonyOS NEXT query-only redirects + persisted auto-check opt-out, and Go daemon `binaryInode` detection.

## [0.3.1] - 2026-12-13

### Added
- **Cross-Platform In-App Auto-Update (macOS, iOS, Android, HarmonyOS NEXT):** Automated release checking with strict HTTPS origin/redirect allowlists, SHA-256 verification, macOS `auto_updates true` Homebrew Cask support, Android APK auto-updater, and HarmonyOS NEXT Settings Updates card.

## [0.3.0] - 2026-12-12

### Added
- **Native HarmonyOS NEXT Companion Client:** Native ArkTS API 12+ State V2 client targeting phone, tablet, and 2-in-1 devices with HUKS AES-GCM host-bound credential storage, strict origin-isolated sidecar web panes, voice capture, and Multi-AGY account switching.
- **Cross-Platform Release Pipeline:** Automated macOS universal DMG, Android APK, and HarmonyOS verification gates.
