# 🚀 Server HLS TikTok CDN: Secure HLS Streaming & Auto Multi-CDN Sync

<p align="center">
  <img src="https://suncodevn.com/storage/products/ahhcMjOO5RFRrdfYRqEH.webp" alt="HLS TikTok Multi-CDN Banner" width="100%" style="border-radius: 12px; box-shadow: 0 8px 30px rgba(0,0,0,0.3);" />
</p>

<p align="center">
  <a href="https://suncodevn.com/products/build-your-own-server-hls-tiktok-cdn-secure-hls-streaming-auto-multi-cdn-sync-5CwJK"><img src="https://img.shields.io/badge/Version-1.0.1-emerald?style=for-the-badge" alt="Version 1.0.1" /></a>
  <a href="https://hls.suncodevn.com"><img src="https://img.shields.io/badge/Live%20Demo-Online-brightgreen?style=for-the-badge&logo=google-chrome" alt="Live Demo" /></a>
  <a href="https://suncodevn.com/products/build-your-own-server-hls-tiktok-cdn-secure-hls-streaming-auto-multi-cdn-sync-5CwJK"><img src="https://img.shields.io/badge/Node.js-18+-green?style=for-the-badge&logo=node.js" alt="Node.js" /></a>
  <a href="https://suncodevn.com/products/build-your-own-server-hls-tiktok-cdn-secure-hls-streaming-auto-multi-cdn-sync-5CwJK"><img src="https://img.shields.io/badge/FFmpeg-HLS%20ABR-blue?style=for-the-badge&logo=ffmpeg" alt="FFmpeg" /></a>
  <a href="https://suncodevn.com/products/build-your-own-server-hls-tiktok-cdn-secure-hls-streaming-auto-multi-cdn-sync-5CwJK"><img src="https://img.shields.io/badge/License-Commercial-orange?style=for-the-badge" alt="Commercial" /></a>
  <a href="https://suncodevn.com/go/telegram"><img src="https://img.shields.io/badge/Telegram-Support-2CA5E0?style=for-the-badge&logo=telegram" alt="Telegram Support" /></a>
</p>

---

## 🌟 Overview

**Server HLS TikTok CDN** is an enterprise-grade, turn-key video streaming and multi-CDN management engine designed to **cut up to 95% of video hosting and bandwidth costs**. 

It enables businesses, webmasters, video platforms, and course creators to deliver high-performance vertical (TikTok-style) and horizontal video streams with zero buffering, multi-CDN auto-failover, hardened anti-theft security, and built-in VAST ad monetization.

### 🔗 Official Product & Live Demo
- 🛒 **Purchase Full Commercial Source Code**: [SuncodeVN Official Store](https://suncodevn.com/products/build-your-own-server-hls-tiktok-cdn-secure-hls-streaming-auto-multi-cdn-sync-5CwJK)
- 🌐 **Live System Demonstration**: [hls.suncodevn.com](https://hls.suncodevn.com)
- 💬 **Direct Consultation & Quick Setup**: [Telegram Support](https://suncodevn.com/go/telegram?text=Xin%20ch%C3%A0o%20SuncodeVN%2C%20t%C3%B4i%20c%E1%BA%A7n%20t%C6%B0%20v%E1%BA%A5n%20source%20code%20Server%20HLS%20TikTok%20CDN.)

---

## 🇻🇳 Tóm Tắt Giải Pháp (Dành Cho Khách Hàng Việt Nam)

Hệ thống **Server HLS TikTok CDN** được phát triển độc quyền bởi SuncodeVN nhằm giải quyết triệt để bài toán **chi phí băng thông và lưu trữ video**:
- **Cắt giảm 95% chi phí CDN**: Tận dụng hạ tầng CDN TikTok và Cloudflare R2 thông qua kỹ thuật bọc phân đoạn Video `.ts` thành `.png` (Fake PNG Camouflage).
- **Stream trực tiếp từ Google Drive**: Tải và transcode ABR theo thời gian thực mà không cần lưu video gốc trên ổ cứng VPS.
- **Bảo mật bản quyền tối đa**: Chống F12 / DevTools, khoá chuột phải, CORS Whitelist tên miền, Watermark IP động chống quay lén màn hình.
- **Chèn quảng cáo VAST**: Tích hợp Pre-roll, Mid-roll, Post-roll kiếm tiền tối đa từ lượt xem video.
- **Giao diện Song Ngữ 100% (VI/EN)**: Dễ dàng quản trị và chuyển đổi linh hoạt.

---

## 📐 High-Level Architecture Flow

```text
[ Google Drive / MP4 Upload ]
              │
              ▼
   [ Stream Queue Worker ] ──> [ FFmpeg Engine (ABR Ladder: 360p-1080p) ]
                                          │
                                          ▼
                         [ Fake PNG Obfuscation Layer ]
                        (Disguises .ts segments as .png)
                                          │
                  ┌───────────────────────┼───────────────────────┐
                  ▼                       ▼                       ▼
      [ TikTok Cookie Storage ]   [ Cloudflare R2 ]       [ Local Edge Storage ]
                  │                       │                       │
                  └───────────────────────┼───────────────────────┘
                                          ▼
                         [ Dynamic Load Balancer ]
                        (Weighted Random + Failover)
                                          │
                                          ▼
                         [ Token & Security Gateway ]
                 (Anti-DevTools, Anti-Hotlink, Geo-Blocking)
                                          │
                                          ▼
                       [ Embed Player / JW Player ]
                       (VAST Ads + Multi-Language CC)
```

---

## 📊 Cost & Architecture Comparison

| Feature / Metric | Traditional Cloud CDN (AWS / Vimeo) | Server HLS TikTok CDN (SuncodeVN) |
|---|---|---|
| **Egress / Bandwidth Cost** | $0.08 - $0.12 / GB *(Very High)* | **$0.00 / GB** via TikTok Storage & R2 Zero-Egress |
| **Server Disk Footprint** | Requires hundreds of GBs for raw MP4s | **Direct GDrive streaming** (Zero local raw storage) |
| **Failover Redundancy** | Single provider vendor lock-in | **Dynamic Multi-CDN Pool** with weighted auto-switch |
| **Anti-Theft Protection** | Basic token or unencrypted URLs | **Anti-DevTools + Floating IP Watermark + Geo-Block** |
| **Monetization** | Requires expensive external ad servers | **Built-in VAST Ad Manager** (Pre/Mid/Post-roll) |
| **License** | Monthly recurring subscription | **One-time purchase, 100% self-hosted source code** |

---

## 🔥 Key Features

### 1. ⚡ Google Drive Direct Streaming & Transcoding
- Input any public Google Drive URL or File ID.
- Streams video directly into the FFmpeg transcode pipeline without saving large raw source files to your server disk.
- Saves hundreds of gigabytes of costly NVMe/SSD server storage.

### 2. 🛡️ Fake PNG Segment Camouflage
- Automatically encodes `.ts` video chunks into `.png` image format with valid PNG headers.
- Allows bypassing generic CDN mime-type restrictions and safely utilizing zero/low-cost image hosting and proxy infrastructure.

### 3. ⚖️ Multi-CDN Load Balancing & Auto-Failover
- **Weighted Load Balancing**: Assign weights to nodes (e.g. TikTok Storage 70%, Cloudflare R2 30%).
- **Failover Routing**: Automatically switches traffic to backup CDNs if an account expires or a server encounters downtime.
- Real-time Quality of Experience (QoE) monitoring: Bandwidth (GB), View counts, Buffering times, and Average watch duration.

### 4. 🔒 Enterprise Anti-Hotlink & Anti-Leech Protection
- **Anti-DevTools Engine**: Proactively detects browser inspector tools, debugger pauses, and window dimension manipulation, instantly locking the stream.
- **Shortcuts & Right-Click Disabled**: Blocks F12, Ctrl+Shift+I, and context menus on player embeds.
- **Domain Whitelist (Strict CORS & Referer)**: Ensures videos only play inside your authorized websites.
- **Floating Dynamic IP Watermark**: Renders semi-transparent, floating viewer IP badges over the video canvas to prevent unauthorized screen recording.
- **Geo-Blocking**: Whitelist or blacklist traffic from specific countries and regions.

### 5. 💰 Advanced VAST Advertising Engine
- Monetize video playback with **Pre-roll, Mid-roll, and Post-roll** ad placements.
- Supports both local video upload (auto-probed duration) and third-party **VAST XML Tags** (JW Player / Google IMA compatible).
- Granular skip controls: Customizable Skip Countdown timer (e.g. skip after 5s), system default, or unskippable.
- Real-time impression tracking (Impressions, Starts, Completes, Errors, and VTR ratios).

### 6. 📝 Interactive Subtitle Studio
- Drag-and-drop subtitle loader supporting **.vtt** and **.srt** formats.
- Real-time text preview modal with syntax formatting.
- Multi-language ISO tagging, default subtitle flags, and one-click bulk deletion.

### 7. 🌐 100% Complete Bilingual Support (i18n)
- Native bilingual switching between **English (EN)** and **Tiếng Việt (VI)**.
- 100% dictionary key parity across all modals, tables, settings, alerts, and notifications.

### 8. 🚀 1-Click Turnkey VPS Auto-Deploy
- Built-in deployment automation script (`deploy/`).
- Connects via SSH to your clean Ubuntu/Debian VPS, inspects hardware, installs Node.js, Nginx, MongoDB, Redis, FFmpeg, PM2, and provisions SSL Let's Encrypt certificates automatically.

---

## 💻 Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Node.js, Fastify, Bull/Redis Queue, Mongoose |
| **Transcoding** | FFmpeg, Fluent-FFmpeg, HLS ABR (Adaptive Bitrate) |
| **Frontend** | React 18, Vite, Tailwind CSS, Lucide Icons, Recharts |
| **Player Engine** | JW Player 8, HLS.js, CDNBye P2P Provider |
| **Database & Cache** | MongoDB (Data persistence), Redis (Queues & Session Caching) |
| **Security** | Dynamic AES HMAC tokens, Referer Verification, Watermark Canvas |

---

## 📸 Screenshots & UI Preview

| Dashboard & Transcoding Progress | Multi-CDN Configuration & Load Balancing |
|:---:|:---:|
| <img src="https://suncodevn.com/storage/products/VpFf3ZXwFo7NgIMXLwHE.webp" width="100%" /> | <img src="https://suncodevn.com/storage/products/LSAgrC8rWUWYvEdjmvas.webp" width="100%" /> |

| VAST Advertising & Skip Settings | Player Embed Security & Anti-DevTools |
|:---:|:---:|
| <img src="https://suncodevn.com/storage/products/TekJLDesU6ktzixwLpfx.webp" width="100%" /> | <img src="https://suncodevn.com/storage/products/AuuWGFemU1wYL79PEin2.webp" width="100%" /> |

---

## ❓ Frequently Asked Questions (FAQ)

#### Q1: Is this a monthly subscription service?
> **No.** When you purchase the package from SuncodeVN, you receive the complete, self-hosted source code. You own and host it permanently on your own server with zero recurring software fees.

#### Q2: What are the minimum server requirements?
> A VPS with **2 vCPU, 2GB RAM** (4GB recommended for heavy simultaneous transcoding), running Ubuntu 20.04/22.04 LTS or Debian 11/12.

#### Q3: Does it work with WordPress, Laravel, or custom websites?
> **Yes.** You can embed videos anywhere using a standard responsive `<iframe>` code, or query the API directly to feed video streams into your custom mobile or web player.

#### Q4: Why is this GitHub repository showcase-only?
> This repository provides the architecture overview, release documentation, and public showcase. The proprietary backend, queue worker, and frontend source code are distributed commercially via SuncodeVN.

---

## 📦 What's Included in the Full Package?

When purchasing the full source code from [SuncodeVN](https://suncodevn.com/products/build-your-own-server-hls-tiktok-cdn-secure-hls-streaming-auto-multi-cdn-sync-5CwJK), you receive:

1. **Full Backend Source Code (`server/`)**: Fastify API, Bull queue processor, transcode worker pipelines, stream security proxy.
2. **Full Frontend Source Code (`client/`)**: Complete React + Tailwind source code with i18n support, charts, and player embed components.
3. **Automated VPS Deployment CLI (`deploy/`)**: Automated Node.js SSH deployment script.
4. **Step-by-Step Deployment Documentation**: Complete environment setup guide for Ubuntu/Debian VPS.
5. **Lifetime Updates**: Free updates and security patches for version 1.x.

---

## 📞 Order & Support Information

To purchase the complete source code or request customized features:

- 🛒 **Official Product Link**: [SuncodeVN - Server HLS TikTok CDN](https://suncodevn.com/products/build-your-own-server-hls-tiktok-cdn-secure-hls-streaming-auto-multi-cdn-sync-5CwJK)
- ✈️ **Telegram**: [@SuncodeVN Support](https://suncodevn.com/go/telegram)
- 🌐 **Website**: [suncodevn.com](https://suncodevn.com)
- 📧 **Email**: admin@suncodevn.com

---

<p align="center">
  <sub>© 2026 SuncodeVN. All rights reserved. Commercial software documentation.</sub>
</p>
