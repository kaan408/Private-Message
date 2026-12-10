<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=220&section=header&text=VICE%20COMMS&fontSize=65&fontColor=ffffff&animation=fadeIn&desc=LEONIDA%20%2F%2F%20V2.0&descAlignY=75" alt="VICE COMMS" width="100%" />

### CONNECT. COMMUNICATE. DISCONNECT.

**Five digits. One room. No persistent chat history.**

A GTA VI-inspired, browser-based, real-time peer-to-peer communication experience.

![WebRTC](https://img.shields.io/badge/WebRTC-P2P-00f0ff?style=for-the-badge&logo=webrtc&logoColor=black)
![PeerJS](https://img.shields.io/badge/PeerJS-1.5.4-ff2a85?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Compatible-7000ff?style=for-the-badge&logo=github)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![UI Language](https://img.shields.io/badge/UI-TR%20%7C%20EN-ff2a85?style=flat-square)

![Version](https://img.shields.io/badge/Version-2.0-ff2a85?style=for-the-badge)
![Privacy](https://img.shields.io/badge/Chat%20Storage-None-00f0ff?style=for-the-badge)
![Encryption](https://img.shields.io/badge/AES-256%20GCM-7000ff?style=for-the-badge)

[About](#-about-the-project) • [Features](#-features) • [Installation](#-installation) • [Security](#-security--privacy) • [Roadmap](#-roadmap)

</div>

---

## 🌴 About the Project

**VICE COMMS V2.0 — Next Generation** is an account-free, browser-based communication application inspired by the neon atmosphere of Leonida. Create a room, share a five-digit code and a private passphrase, and communicate without an application-managed persistent message history.

No dedicated application backend or database is required. Internet access and external signaling services are still necessary.

## ⚡ Features

| Feature | Description |
| :--- | :--- |
| 🔢 Room codes | Cryptographically generated five-digit codes. |
| 💬 Group messaging | Up to eight participants, including the host. |
| 🎙 Voice calls | WebRTC audio with microphone on/off controls; host-to-guest connections. |
| 📁 File sharing | Encrypted transfers up to 1 MiB; optional manual downloads. |
| 🔐 Room passphrase | Shared passphrase of at least 12 characters. |
| 🛡 Encryption | AES-256-GCM for text and file packets, plus WebRTC transport encryption. |
| 📷 QR invitations | Scan with a device camera or QR reader to open the room URL. |
| 🌐 Languages | Turkish and English interface toggle. |
| 📱 PWA | Manifest, app icons and network-only service worker; installation depends on browser support. |
| 🧹 Ephemeral chat | Clear the conversation or leave the room; no application-managed persistent chat storage. |
| 🌆 Neon UI | Sunset gradients, retro scanlines and responsive layout. |

## 📡 How It Works

```mermaid
flowchart TD
    S[PeerJS signaling] -. Connection setup .-> H[Host browser]
    S -. Connection setup .-> A[Guest A]
    S -. Connection setup .-> B[Guest B]
    H <-->|Encrypted WebRTC data| A
    H <-->|Encrypted WebRTC data| B
```

The host relays group messages and files between guests. Every authenticated participant shares the room encryption key. Voice calls use separate WebRTC media connections between host and guests, not a full group audio mesh.

## 🎮 Usage

1. Open the site over HTTPS and select **EN / TR** to choose your language.
2. Enter a strong, unique room passphrase (12 characters minimum) and select **Create Room**.
3. Share the generated code or QR invitation. Share the passphrase separately through a trusted channel.
4. Guests enter the code and passphrase, then select **Join Room**.
5. Use **Send**, **File**, or **Voice On** to communicate. Both endpoints must enable voice for a call.
6. Select **Clear** to remove local displayed messages and file links, or **Leave** to terminate your session.

## 🛠 Installation

### Local development

Extract the project archive and run:

```bash
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). Localhost supports Web Crypto in modern browsers; use HTTPS for deployment and PWA service worker registration.

### GitHub Pages

Upload all project files to the repository root. In **Settings → Pages**, select **Deploy from a branch**, choose your default branch and `/(root)`, then save. Open the published HTTPS URL when deployment finishes.

### Project structure

```text
VICE-COMMS/
├── index.html              # Application UI and communication logic
├── manifest.webmanifest    # PWA metadata
├── sw.js                   # Network-only service worker
├── icon-192.png            # App icon
├── icon-512.png            # High-resolution app icon
└── README.md               # Documentation
```

## 🧬 Technology Stack

| Technology | Purpose |
| :--- | :--- |
| HTML5 / CSS3 / JavaScript | Application and neon interface |
| PeerJS 1.5.4 / WebRTC | Signaling, data channels and audio |
| Web Crypto API | PBKDF2-SHA-256 (600,000 iterations), AES-256-GCM, random 96-bit IVs |
| QRCode.js | QR invitation generation |
| Web App Manifest / Service Worker | PWA support |
| Google Fonts | Typography |

## 🔒 Security & Privacy

**Zero persistent chat storage is a design goal, not a guarantee of anonymity or forensic erasure.**

- No application database, LocalStorage, SessionStorage or IndexedDB for messages.
- Text and file packets are encrypted using the shared room key before transmission.
- Chat content and temporary file URLs are held in browser memory during the session.
- Leaving or clearing the chat removes displayed messages and revokes tracked file URLs; leaving also stops microphone tracks and destroys the peer connection.
- The service worker does not cache chat data. No application analytics or audio recording is implemented.

> [!IMPORTANT]
> PeerJS signaling, STUN, CDNs and font providers may observe network metadata. Participants may copy, screenshot, record or download content. A shared passphrase does not verify individual identities, and weak passphrases may be guessed offline. Group participants and the host can read room content. This application has not undergone an independent security audit.

## 🚧 Known Limitations

- Direct connectivity can fail behind restrictive NAT or firewalls; no TURN server is configured.
- The host must remain connected for group messaging. The guest participant counter reflects local connections rather than the entire room.
- QR joining uses an external scanner or camera; there is no built-in QR scanner.
- Voice is host-to-guest, not full group conferencing. Voice uses WebRTC encryption rather than the application AES packet layer.
- PWA support does not imply offline communication or a native Android APK.
- Clearing one device does not erase another participant's messages. Manual downloads remain on disk.
- Live multi-device interoperability, installation and security testing remain pending.

## 🗺 Roadmap

### V2.0 — Implemented in source

- [x] Five-digit rooms and ephemeral text chat
- [x] Shared passphrase and encrypted text/file packets
- [x] Host-relayed group messaging and file sharing
- [x] Host-to-guest voice calls
- [x] QR invitations and bilingual interface
- [x] PWA assets and session cleanup

### Proposed future improvements

- [ ] Multi-device integration tests and independent security review
- [ ] Full group voice conferencing and accurate participant counts
- [ ] Explicit connection approval and individual identity verification
- [ ] Delivery acknowledgments and more robust connection recovery

Future changes should preserve the no-persistent-chat-storage design. No release dates are promised.

## 🤝 Contributing

Report reproducible bugs through GitHub Issues. Never include private messages, room passphrases or sensitive connection information in bug reports. Submit improvements through pull requests.

## 📄 License & Trademark Notice

The project license has not been specified. Consult the repository owner before redistribution. VICE COMMS is an independent fan-inspired project, not affiliated with Rockstar Games or Take-Two Interactive.

---

<div align="center">

**VICE COMMS // LEONIDA NETWORK**

*No account. No persistent chat history. Just a room and a connection.*

If you enjoy this project, consider giving it a ⭐ on GitHub!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=100&section=footer" width="100%" alt="VICE COMMS footer" />

</div>
