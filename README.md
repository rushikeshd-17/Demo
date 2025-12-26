# NexChat | Anonymous P2P Video Chat 🎥

NexChat is a high-performance, anonymous video chatting platform built with **WebRTC** and **Socket.io**. It enables real-time, peer-to-peer communication between strangers worldwide with zero latency and complete privacy.



## 🚀 Key Features
- **P2P Video & Audio:** Direct data streaming between users via WebRTC for maximum privacy and speed.
- **Anonymous Matching:** Instant pairing with global users without the need for registration or login.
- **Responsive UI:** A sleek, dark-themed interface built with Tailwind CSS, optimized for both Desktop and Mobile.
- **Secure Signaling:** Robust `Node.js` signaling server to handle peer discovery and handshakes.
- **Community First:** Integrated community guidelines and safety-first UI design.

## 🛠️ Tech Stack
- **Frontend:** HTML5, Tailwind CSS, JavaScript (ES6+)
- **Real-Time:** WebRTC, Socket.io
- **Backend:** Node.js, Express
- **Architecture:** Peer-to-Peer (P2P) Signaling

```js
let x=0;
console.log("HI")
```

This is a footnote[^1]. Another footnote[^2].
[^1]:My reff
[^2]:another footnote

[![My Skills](https://skillicons.dev/icons?i=mongodb,express,react,nodejs,ts,tailwind,github)](https://skillicons.dev)

| Method | Endpoint    |       Description           |
| :---   | :---:       | :---                        |
| GET    | /api/users  | Fetches all active users    |
| POST   | /api/chat   | Starts a new WebRTC session |

- [x] first
- [x] one
- [ ] two
- [ ] secomd 

<details>
  <summary>Click here to see the Installation Steps 🛠️</summary>

  1. Clone the repo: `git clone ...`
  2. Install dependencies: `npm install`
  3. Start the server: `npm start`
  
</details>


> [!NOTE]
> Useful information that users should know, even when skimming.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

```mermaid
  graph TD
    UserA[User A] -->|1. Connects| Socket[Socket.io Server]
    UserB[User B] -->|1. Connects| Socket
    Socket -->|2. Exchange Signals| UserA
    Socket -->|2. Exchange Signals| UserB
    UserA <-->|3. P2P Video Stream| UserB
    UserA --- DB[(MongoDB)]
```

## 📁 Project Structure
```text
├── docs/               # Frontend Assets
│   ├── index.html      # Landing Page
│   ├── media.html      # Video Chat Interface
│   └── guidelines.html # Safety Rules Page
├── server/             # Backend Signaling Logic (Socket.io)
├── LICENSE             # MIT License

└── README.md           # Project Documentation




