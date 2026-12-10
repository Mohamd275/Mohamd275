<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6D28D9,100:2563EB&height=140&section=header&text=Mohamed&fontSize=52&fontColor=ffffff&fontAlignY=42&desc=Mobile%20%E2%80%A2%20Backend%20%E2%80%A2%20Realtime%20Systems&descSize=18&descAlignY=72" width="100%" alt="Mohamed — Mobile, Backend and Realtime Systems" />

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&pause=1200&color=6D28D9&center=true&vCenter=true&width=640&lines=Flutter+%26+Android+Developer;Node.js+%2B+TypeScript+Backend+Engineer;Realtime+voice+rooms+%26+live+streaming;On-device+OCR+for+Arabic+documents" alt="Flutter developer, backend engineer, realtime systems, OCR" />

<p>
  <a href="https://github.com/Mohamd275"><img src="https://img.shields.io/badge/GitHub-Mohamd275-111827?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/Focus-Mobile%20%26%20Backend-6D28D9?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Languages-Arabic%20%7C%20English-2563EB?style=flat-square" alt="Languages" />
  <img src="https://komarev.com/ghpvc/?username=Mohamd275&label=Views&color=6D28D9&style=flat-square" alt="Profile views" />
</p>

</div>

---

### About

I build mobile products end to end, from the Flutter or Android client through to the backend that runs it in production.
Most of my work is realtime: voice rooms, live streaming, in-app economies and the infrastructure behind them.
I also work on computer vision for mobile, including offline Arabic OCR for identity documents.

<table>
  <tr>
    <td valign="top" width="33%">
      <b>📱 Mobile</b><br/>
      Cross-platform apps in Flutter, native Android in Java, camera and on-device ML.
    </td>
    <td valign="top" width="33%">
      <b>⚙️ Backend</b><br/>
      Typed Node.js services, realtime gateways, job queues, PostgreSQL and Redis.
    </td>
    <td valign="top" width="33%">
      <b>🚢 Delivery</b><br/>
      Docker, self-hosted VPS deployments, admin dashboards and documentation.
    </td>
  </tr>
</table>

---

### Tech Stack

| Area | Technologies |
|:--|:--|
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=flat-square) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![BullMQ](https://img.shields.io/badge/BullMQ-DC382D?style=flat-square) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| **Realtime & Media** | ![LiveKit](https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square) ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **AI & Vision** | ![Tesseract](https://img.shields.io/badge/Tesseract_OCR-5A5A5A?style=flat-square) ![Cloud Vision](https://img.shields.io/badge/Google_Cloud_Vision-4285F4?style=flat-square&logo=googlecloud&logoColor=white) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

### Featured Projects

#### 🎙️ Riwaq Chat &nbsp;·&nbsp; Social voice-chat and live-streaming platform &nbsp;<sub>`private repository`</sub>

A complete product: voice rooms with seats, live video, virtual gifts and coins, rankings, events and group games.
It started on Firebase and now runs on its own self-hosted backend, which replaced Firestore, Realtime Database, Storage and Cloud Functions.

| Component | What it does | Built with |
|:--|:--|:--|
| **Mobile app** | Android, iOS and web client | Flutter · GetX · Freezed · LiveKit · Socket.IO |
| **API** | Accounts, rooms, wallet, gifts, rankings | Fastify 5 · TypeScript · Zod · PostgreSQL 16 |
| **Realtime gateway** | Room state, seats, chat and gift events | Socket.IO · Redis adapter |
| **Worker** | Background jobs and scheduled tasks | BullMQ · Redis 7 |
| **Admin dashboard** | Moderation, catalogs, analytics | React 19 · TypeScript · Redux Toolkit |
| **Infrastructure** | One-command deployment with automatic TLS | Docker Compose · Caddy · LiveKit server |

```mermaid
flowchart LR
    App["📱 Flutter app"] -->|REST| API["Fastify API"]
    App <-->|WebSocket| RT["Realtime gateway"]
    App <-->|Audio & video| LK["LiveKit"]
    Admin["🖥️ React dashboard"] -->|REST| API
    API --> PG[("PostgreSQL")]
    API --> RD[("Redis")]
    RT --> RD
    API -->|jobs| Q["BullMQ worker"]
    Q --> PG
```

<sub>Designed for 10+ concurrent rooms of up to 50 people each (around 500 concurrent users).</sub>

<br/>

#### 🪪 Syrian ID Card Reader &nbsp;·&nbsp; Arabic OCR for national ID cards on Android

An Android scanner that reads the Syrian national ID card with a bank-style live camera screen and fills in the form automatically.

- **Live scan screen**: card frame, flash and automatic capture of the sharpest frame
- **Works offline**: Tesseract for Arabic names and a custom reader for the red national ID digits
- **Higher accuracy**: reads several frames and keeps the value that appears most often
- **Robust parsing**: finds each field by its printed label, so it still works when the line order changes
- **Optional cloud engines**: Google Cloud Vision or OCR.space, plus a Firebase Function that keeps the API key out of the APK

`Java` `Android` `Tesseract` `Google Cloud Vision` `OCR.space` `Firebase Functions`

<a href="./syrian-id-reader"><img src="https://img.shields.io/badge/View_project-6D28D9?style=for-the-badge&logo=github&logoColor=white" alt="View project" /></a>

---

### GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Mohamd275&show_icons=true&count_private=true&include_all_commits=true&hide_border=true&theme=transparent&title_color=6D28D9&icon_color=2563EB&text_color=6B7280" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mohamd275&layout=compact&langs_count=6&hide_border=true&theme=transparent&title_color=6D28D9&text_color=6B7280" alt="Top languages" />
  <br/>
  <img src="https://streak-stats.demolab.com?user=Mohamd275&hide_border=true&background=00000000&ring=6D28D9&fire=6D28D9&currStreakLabel=2563EB&sideLabels=6B7280&dates=6B7280&stroke=6B728040" alt="Contribution streak" />
</div>

---

<div align="center">

**Open to collaboration on mobile and realtime products.**

<a href="https://github.com/Mohamd275"><img src="https://img.shields.io/badge/github.com%2FMohamd275-111827?style=for-the-badge&logo=github&logoColor=white" alt="github.com/Mohamd275" /></a>

</div>
