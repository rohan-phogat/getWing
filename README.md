# Wingman

Control your Mac (or Windows PC, in beta) from your phone over an **end-to-end encrypted** connection — answer **Claude Code** chats, work in **VS Code**, browse files, check **Chrome**, and **keep your Mac awake with the lid closed**.

**Website:** https://getwingman.tech · **Pricing:** 7-day free trial, then one-time licenses from $24 · **Support:** support@getwingman.tech

## What Wingman Does

- **Claude Code on your phone:** Read open Claude Code chats in VS Code, approve or deny command prompts, reply, and get notified when a chat finishes.
- **VS Code & Copilot on your phone:** Browse project files, search, run commands in the terminal, review git changes, and ask GitHub Copilot.
- **Files & Chrome:** Browse Desktop, Documents, and Downloads, and view your Mac's own Chrome tabs and logins.
- **Keep awake (lid closed):** Keep a MacBook running with the lid shut without an external monitor, with configurable battery and thermal cutoffs.
- **Away alerts:** Get alerted on your phone if someone unlocks your computer while you are away, with a one-tap lock button.
- **Pop-up windows & notification cards (macOS):** Keep Claude or Copilot chats in dedicated tabbed or split windows on your Mac.

## Download & Install

| Platform | Requirement | Install |
|---|---|---|
| **macOS** | Apple silicon (M1+), macOS 13.5+ | Download `Wingman.dmg` from [Latest Release](https://github.com/rohan-phogat/getWing/releases/latest) or run `curl -fsSL https://getwingman.tech/install.sh \| bash` |
| **Windows (beta)** | Windows 10 (1809+) / 11, 64-bit | Download `Wingman-Windows.zip` or run `irm https://getwingman.tech/install.ps1 \| iex` |
| **Android** | Android 6+ | [Download latest APK](https://getwingman.tech/download/android) |
| **iPhone / Any browser** | Safari / modern browser | [4-step Home Screen web app guide](https://getwingman.tech/iphone) |

## Security & Privacy

- All traffic between your phone and computer is sealed with **AES-256-GCM** end-to-end encryption. Wingman's relay forwards encrypted bytes only.
- Local service listens strictly on loopback (`127.0.0.1:7878`) — no open router ports.
- One-time 2-minute QR pairing, local **Allow** dialog, scrypt-hashed PIN, and WebAuthn passkeys on the web app.
- Every release includes SHA-256 checksums (`Wingman.dmg.sha256`, `Wingman-Windows.zip.sha256`) to verify integrity.
- **Full breakdown:** [Security architecture](https://getwingman.tech/security) · [Privacy Policy](https://getwingman.tech/privacy)

## Guides & Links

- [Features](https://getwingman.tech/features)
- [Claude Code on your phone](https://getwingman.tech/claude-code-on-phone)
- [Wingman vs Claude Code Remote Control](https://getwingman.tech/compare/claude-code-remote-control)
- [VS Code on your phone](https://getwingman.tech/vs-code-on-phone)
- [Control your Mac from Android](https://getwingman.tech/control-mac-from-android)
- [Keep your Mac awake with the lid closed](https://getwingman.tech/keep-mac-awake)
- [First-time Mac setup guide](https://getwingman.tech/setup/mac)
- [Pricing & 7-day trial](https://getwingman.tech/pricing)
- [FAQ](https://getwingman.tech/faq)
- [Release notes](https://getwingman.tech/updates) · [RSS feed](https://getwingman.tech/updates/feed.xml)
