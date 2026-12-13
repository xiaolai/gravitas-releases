# Gravitas Privacy Policy

**Effective Date:** December 8, 2026

Gravitas is a local-first companion client for your own self-hosted Gravitas daemon running on your Mac. We designed Gravitas so that your conversations, workspace files, credentials, and voice recordings stay under your direct control.

## 1. Data We Collect

**None.** The Gravitas developer does not operate backend servers for the app, does not require an account, does not collect personal data, and does not embed third-party analytics, advertising SDKs, or cross-app tracking.

## 2. How Gravitas Connects

- **Self-Hosted Connection Only:** Gravitas connects directly to the host address you configure on your local network (LAN) or private VPN/Tailscale network.
- **No Developer Relay:** Prompts, chat history, attachments, and sidecar web boards are exchanged strictly between your Apple device and your own self-hosted Gravitas daemon.
- **Offline Demo Workspace:** If you choose **Explore Demo Workspace**, Gravitas runs entirely on-device in memory with zero network traffic and zero modification to your saved host profiles.

## 3. On-Device Storage

- **Keychain & UserDefaults:** Host pairing tokens are stored locally in the Apple Keychain; non-sensitive app preferences (such as layout split ratios, typography, and saved host display names) are stored locally in `UserDefaults`.
- **Deletion:** You can remove any saved host or token at any time in **Settings**, or remove all local data by uninstalling the app.

## 4. Optional System Permissions

Gravitas only requests system permissions when you actively use the corresponding feature:

- **Local Network:** Used to reach your self-hosted Gravitas daemon on your LAN or private network.
- **Microphone & Speech Recognition:** Optional; used only when you press the voice input button to transcribe spoken prompts. Audio is processed on-device or sent exclusively to your own configured Gravitas daemon.
- **Camera:** Optional; used only when you scan a pairing QR code in **Settings** to configure your daemon host and token. Camera frames are never saved or uploaded.
- **Notifications:** Optional; requested only after you connect to a host, used to alert you when an agent turn completes or requests approval.

## 5. Third-Party Services

If you configure your own self-hosted Gravitas daemon to use third-party AI model or speech-to-text providers using your own API keys, requests sent from your daemon to those providers are governed by those providers' respective privacy policies. Gravitas itself does not mediate or observe that traffic.

## 6. Contact & Source Code

Gravitas is developed in the open. If you have privacy questions or security reports, please open an issue at:

- https://github.com/xiaolai/gravitas-releases
