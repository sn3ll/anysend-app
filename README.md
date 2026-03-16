<div align="center">

<img src="https://anysend.to/icons/icon-512.png" width="96" alt="AnySend logo" />

# AnySend

### Browser-based P2P file transfer. Any device. Any OS. No accounts.

[![Live](https://img.shields.io/badge/Live-anysend.to-6c63ff?style=flat-square)](https://anysend.to)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](#license)
[![WebRTC](https://img.shields.io/badge/WebRTC-DataChannels-green?style=flat-square)](#how-it-works)
[![OPFS](https://img.shields.io/badge/OPFS-streaming-orange?style=flat-square)](#large-file-handling-opfs)

**[anysend.to](https://anysend.to)** — Open it on both devices. Drop a file. Share the 6-character code. Done.

</div>

---

## What is AnySend?

AnySend is a **peer-to-peer file transfer tool** that runs entirely in the browser. No app to install, no account to create, no file size limit. Files go directly from one device to another — nothing is uploaded to any server.

Think of it as **AirDrop for the web** — except it works between iPhone and Android, Mac and Windows, phone and Smart TV. If the device has a modern browser, AnySend works.

```
Sender                     Receiver
  │                           │
  │  opens anysend.to         │  opens anysend.to
  │  drops file               │  enters 6-char code
  │                           │
  └──── WebRTC DataChannel ───┘
         (direct P2P, encrypted)
         no server in the middle
```

---

## How It Works

### 1. Signaling
When the sender drops a file, the frontend connects to a lightweight WebSocket signaling server and requests a room. The server returns a 6-character room ID (`ABC123`). This ID is all the receiver needs.

### 2. WebRTC handshake
When the receiver enters the code, the signaling server facilitates a standard WebRTC offer/answer exchange and ICE candidate negotiation. Once both peers have exchanged candidates, the P2P DataChannel opens — the signaling server's job is done.

### 3. File transfer
Files are sliced into **64KB chunks** and sent over the `RTCDataChannel`. Flow control is handled via the `bufferedAmountLowThreshold` API — the sender pauses when the DataChannel buffer exceeds 256KB and resumes when it drains to 64KB. This prevents Chrome's 16MB hard buffer limit from stalling large transfers.

### 4. Large file handling (OPFS)
For files **> 50MB**, the receiver uses the browser's [Origin Private File System (OPFS)](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system) to stream chunks directly to disk as they arrive. This keeps memory usage flat at ~64KB regardless of file size — no more `RangeError: Array buffer allocation failed` on 400MB transfers.

For files ≤ 50MB, chunks are held in memory and combined into a `Blob` for a direct download trigger.

### 5. Encryption
WebRTC DataChannels are encrypted with **DTLS 1.2+** by default — the same encryption used in WebRTC video calls (Google Meet, etc.). No additional encryption layer is needed.

---

## Why not just use...

| Method | Problem |
|--------|---------|
| **AirDrop** | Apple devices only. Same room required. |
| **Nearby Share** | Android + Windows only. Same network required. No iPhone. |
| **WeTransfer** | Files uploaded to their servers. 2GB limit on free tier. 7-day expiry. |
| **Bluetooth** | ~3 MB/s. Impractical for anything over a few MB. iPhone doesn't support BT file transfer to non-Apple devices. |
| **Email** | 25MB attachment limit. |
| **WhatsApp** | Compresses photos and videos. Large files blocked. |
| **Google Drive** | Requires account. Files stored on Google's servers. |

**AnySend** — works between any two devices, any file size, no server storage, no account.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | TypeScript, Vite, vanilla DOM |
| P2P transfer | WebRTC DataChannels (`RTCDataChannel`) |
| Large file streaming | Origin Private File System (OPFS) |
| QR generation | `qrcode` npm package |
| PWA | `vite-plugin-pwa`, Workbox |
| Signaling server | Node.js + `ws` (WebSocket) |
| Frontend hosting | Vercel |
| Signaling hosting | Render |
| ICE/TURN | Standard STUN + TURN for NAT traversal |

---

## Performance

- **Same Wi-Fi:** 50–200 MB/s (limited by local network, not AnySend)
- **Cross-network:** Limited by the sender's upload bandwidth
- **Memory usage (receiver):** ~64KB regardless of file size (OPFS streaming)
- **Supported file size:** No limit — tested to 4GB+

---

## Browser Support

| Browser | Send | Receive |
|---------|------|---------|
| Chrome 86+ | ✅ | ✅ |
| Edge 86+ | ✅ | ✅ |
| Firefox 80+ | ✅ | ✅ |
| Safari 15+ | ✅ | ✅ |
| Chrome Android | ✅ | ✅ |
| Safari iOS 15+ | ✅ | ✅ |
| Samsung Internet | ✅ | ✅ |

OPFS (large file streaming) requires Chrome/Edge 86+ or Safari 15.2+. Firefox OPFS support added in Firefox 111. On unsupported browsers, files ≤ 50MB still work via in-memory mode.

---

## Guides

Step-by-step guides for common device combinations:

### Mobile to Mobile
- [iPhone to Android](https://anysend.to/guides/iphone-to-android) — no native option exists, this is the easiest method
- [Android to iPhone](https://anysend.to/guides/android-to-iphone)
- [Transfer files between two phones](https://anysend.to/guides/transfer-files-between-phones)
- [iPhone to iPad](https://anysend.to/guides/iphone-to-ipad)

### Mobile to Computer
- [iPhone to PC (Windows)](https://anysend.to/guides/iphone-to-pc) — no iTunes, no cable
- [iPhone to Mac](https://anysend.to/guides/iphone-to-mac) — when AirDrop fails
- [Android to Mac](https://anysend.to/guides/android-to-mac) — skip Android File Transfer
- [Android to PC](https://anysend.to/guides/android-to-pc)
- [Phone to Laptop](https://anysend.to/guides/phone-to-laptop) — any phone, any laptop

### Computer to Mobile
- [PC to iPhone](https://anysend.to/guides/pc-to-iphone) — no iTunes
- [Mac to iPhone](https://anysend.to/guides/mac-to-iphone)
- [Windows to Android](https://anysend.to/guides/windows-to-android)

### Computer to Computer
- [Mac to Windows](https://anysend.to/guides/mac-to-windows)
- [Between Two Computers](https://anysend.to/guides/between-two-computers)

### Consoles & TV
- [iPhone to PlayStation (PS4/PS5)](https://anysend.to/guides/iphone-to-playstation)
- [iPhone to Xbox](https://anysend.to/guides/iphone-to-xbox)
- [Android to Xbox](https://anysend.to/guides/android-to-xbox)
- [Android to Smart TV](https://anysend.to/guides/android-to-tv)

### Topic Guides
- [AirDrop Alternative for Windows & Android](https://anysend.to/guides/airdrop-alternative) — cross-platform AirDrop
- [Send Large Files Free](https://anysend.to/guides/send-large-files) — no size limit
- [WeTransfer Alternative](https://anysend.to/guides/webtransfer-alternative) — no 2GB cap, no server storage
- [Share Photos Without Losing Quality](https://anysend.to/guides/share-photos-without-losing-quality) — WhatsApp compresses yours
- [Send Files Anonymously](https://anysend.to/guides/send-files-anonymously) — no account, no logs
- [Transfer Without a USB Cable](https://anysend.to/guides/without-usb-cable) — fully wireless
- [Share Files on the Same Wi-Fi](https://anysend.to/guides/share-files-same-wifi) — fastest local method
- [Share Files with Someone Far Away](https://anysend.to/guides/share-files-with-someone-far-away) — works across countries
- [School Chromebook File Sharing](https://anysend.to/guides/share-files-school-chromebook) — no admin rights needed
- [Chromebook to Phone](https://anysend.to/guides/chromebook-to-phone)

[→ All guides](https://anysend.to/guides)

---

## Privacy

- **No server storage** — files are never uploaded anywhere
- **No accounts** — no email, name, or password required
- **No transfer logs** — the signaling server records connection events (room create/join), not file content
- **Encrypted in transit** — WebRTC DTLS 1.2+ on all DataChannel traffic
- **IP addresses** — used for WebRTC connection establishment (standard WebRTC behaviour). Use a VPN if you need to mask your IP from the recipient.

[Full privacy policy →](https://anysend.to/privacy)

---

## Self-Hosting

The signaling server is a standalone Node.js/WebSocket process with no external dependencies beyond `ws`. To point the frontend at your own signaling server, set the `VITE_WS_URL` environment variable at build time.

The frontend is a static site — deployable to any CDN (Vercel, Netlify, Cloudflare Pages, S3+CloudFront).

---

## Similar Projects

- [Snapdrop](https://github.com/RobinLinus/snapdrop) / [Pairdrop](https://github.com/schlagmichdoch/PairDrop) — LAN-only, no cross-network support
- [Wormhole.app](https://wormhole.app) — P2P but 5GB limit on free tier
- [Send Anywhere](https://send-anywhere.com) — requires app install

AnySend differs in: cross-network P2P (not LAN-only), no file size limit, OPFS streaming for large files, no app install on either side.

---

## License

MIT — do whatever you want with it.

---

<div align="center">

**[Try AnySend →](https://anysend.to)**

Made with WebRTC, OPFS, and a deep frustration with AirDrop being Apple-only.

</div>
