<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=220&section=header&text=VICE%20COMMS&fontSize=65&fontColor=ffffff&animation=fadeIn&desc=LEONIDA%20%2F%2F%205-DIGIT%20P2P&descAlignY=75" alt="VICE COMMS" width="100%" />

### CONNECT. COMMUNICATE. DISCONNECT.

**Five digits. Two users. One connection.**

A GTA VI-inspired, browser-based, real-time peer-to-peer messaging experience.

![WebRTC](https://img.shields.io/badge/WebRTC-P2P-00f0ff?style=for-the-badge&logo=webrtc&logoColor=black)
![PeerJS](https://img.shields.io/badge/PeerJS-1.5.4-ff2a85?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Compatible-7000ff?style=for-the-badge&logo=github)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![UI Language](https://img.shields.io/badge/UI-Turkish-ff2a85?style=flat-square)

[About](#-about-the-project) • [Features](#-features) • [Installation](#-installation) • [Security](#-security--privacy) • [Roadmap](#-roadmap)

</div>

---

## 🌴 About the Project

**VICE COMMS** is a lightweight web application that enables one-to-one messaging through a five-digit room code, without requiring an account. Neon colors, sunset gradients, and retro scanlines bring the atmosphere of Leonida to a modern communication interface.

The entire application lives in a single `index.html` file. No dedicated application backend, database, or build process is required. Connection establishment relies on PeerJS signaling infrastructure.

## ⚡ Features

| Feature | Description |
| :--- | :--- |
| 🔢 **Five-digit room codes** | Randomly generated connection IDs between 10000 and 99999. |
| 💬 **Real-time messaging** | Bidirectional text messaging over WebRTC DataChannels. |
| 👤 **Account-free access** | No registration, login, or profile creation required. |
| 🔐 **Transport encryption** | Built-in WebRTC DTLS encryption. |
| 🕒 **Message timestamps** | Local timestamps using Turkish time formatting. |
| 🌆 **Neon interface** | Pink, cyan, and purple palette with retro visual effects. |
| 📱 **Flexible layout** | CSS layout designed to accommodate different screen widths. |
| 🧹 **Ephemeral conversations** | No persistent message history or application database. |
| 🛡️ **HTML escaping** | Special HTML characters in incoming text are escaped. |
| 🚀 **Static deployment** | Compatible with GitHub Pages. |

## 📡 How It Works

```mermaid
sequenceDiagram
    participant H as Host
    participant S as PeerJS Signaling
    participant G as Guest
    H->>S: Register five-digit Peer ID
    G->>S: Request connection using room code
    S-->>H: Connection information
    S-->>G: Connection information
    H<<->>G: WebRTC DataChannel / DTLS
    H->>G: Message
    G->>H: Reply
```

PeerJS manages signaling to establish the connection. Messages travel over a WebRTC data channel; depending on network conditions, a TURN relay may be required.

## 🎮 Usage

The current application interface is in Turkish. English translations are provided below.

| Host | Guest |
| :--- | :--- |
| 1. Select **ODA OLUŞTUR** (Create Room). | 1. Select **ODAYA KATIL** (Join Room). |
| 2. Wait until the room is ready. | 2. Enter the code received from your friend. |
| 3. Share the five-digit code with your friend. | 3. Select **SOHBETE BAĞLAN** (Connect to Chat). |
| 4. Wait for the connection to open. | 4. Start chatting. |

Press **Enter** or **GÖNDER** (Send) to send a message. Select **BAĞLANTIYI KES** (Disconnect) to end the session.

## 🛠 Installation

### Requirements

- A modern browser with WebRTC support
- Internet access and access to the PeerJS service
- Optional Python 3 for local HTTP hosting

### Run Locally

Download the repository using **Code → Download ZIP**, extract the archive, and open a terminal in the project directory:

```bash
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000) in your browser. You can try the connection using two browser tabs.

### Deploy to GitHub Pages

1. Upload `index.html` and `README.md` to the repository root.
2. Navigate to **Settings → Pages**.
3. Choose **Deploy from a branch** as the source.
4. Select `main` (or your default branch) and `/(root)`, then save.
5. Once deployment completes, open the published URL shown in the Pages settings.

## 🧬 Technology Stack

| Technology | Purpose |
| :--- | :--- |
| HTML5 | Application structure |
| CSS3 | Neon theme, interaction transitions, and layout |
| Vanilla JavaScript | Room management, messaging, and DOM operations |
| [PeerJS 1.5.4](https://peerjs.com/) | Peer connections and signaling |
| [WebRTC](https://webrtc.org/) | Real-time data channels |
| Google Fonts | Montserrat and Rajdhani typography |

```text
VICE-COMMS/
├── index.html    # HTML, CSS, and JavaScript application
└── README.md     # Project documentation
```

## 🔒 Security & Privacy

WebRTC data channels are encrypted in transit using DTLS. The application does not store messages in its own database, and the displayed conversation history disappears when the page is refreshed.

> [!IMPORTANT]
> A five-digit room code is not a cryptographic password or an authentication mechanism. Anyone who knows or guesses the code may attempt to connect. There is no additional identity verification layer. For sensitive communications, use a security-audited solution.

The application uses third-party dependencies, including the PeerJS CDN, default signaling service, and Google Fonts. Network information and connection metadata may be shared with these services. Peer-to-peer connections may also expose your IP address to the other participant.

## 🚧 Known Limitations

- The current interface is designed for one-to-one text messaging; group chats are not supported.
- Room code validation checks length only, not whether every character is a digit.
- The room code collision handler needs to be corrected to use `peer.on('error', ...)`.
- NAT, firewall, or signaling issues may prevent connections.
- Automatic reconnection and incoming connection approval are not implemented.

## 🗺 Roadmap

The following are proposed improvements, not currently implemented features.

- [ ] Improved room code validation and collision handling
- [ ] Accept or decline incoming connection requests
- [ ] Automatic reconnection and improved error handling
- [ ] Message delivery status and typing indicators
- [ ] Voice messages and file transfers
- [ ] Mobile interface improvements
- [ ] Optional stronger authentication

## 🤝 Contributing

Use GitHub **Issues** to report bugs or suggest improvements. To contribute code, fork the repository, make your changes on a separate branch, and submit a pull request.

## 📄 License & Trademark Notice

The project license has not been specified in this documentation. Check the license established by the repository owner for usage and redistribution terms.

VICE COMMS is an independent fan-inspired design and does not claim any official affiliation with Rockstar Games or Take-Two Interactive.

---

<div align="center">

**VICE COMMS // LEONIDA NETWORK**

*No account. Just a code and a connection.*

If you enjoy this project, consider giving it a ⭐ on GitHub!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7000ff,50:ff2a85,100:ff7b00&height=100&section=footer" width="100%" alt="VICE COMMS footer" />

</div>
