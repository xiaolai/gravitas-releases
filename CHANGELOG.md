# Changelog

All notable public releases of **Gravitas** are documented in this file.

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
