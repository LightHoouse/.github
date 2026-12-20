<p align="center"><img src="assets/lighthouse.png" alt="Lighthouse" width="520" /></p>

# Lighthouse

Lighthouse is a personal lab assistant that helps students follow computer practicums at their own pace with an on-screen guide cursor, while helping lab assistants record workflows and monitor who falls behind.

---

## Achievement

**1st Place - STACK 2026 (GDGoC ITB Hackathon)**<br />
Case: **Smarter Campus and Learning** · Team: **Utopia**

Lighthouse by Team Utopia was awarded 1st Place at [STACK 2026](https://gdgoncampusitb.com/hackathon), the hackathon hosted by Google Developer Group on Campus Bandung Institute of Technology (GDGoC ITB).

<p align="center">
  <img src="assets/stack-2026-gdgoc-itb-1.jpeg" alt="Lighthouse Team Utopia 1st Place STACK 2026 GDGoC ITB on stage" width="32%" />
  <img src="assets/stack-2026-gdgoc-itb-2.jpeg" alt="Lighthouse Team Utopia 1st Place STACK 2026 award and certificate" width="32%" />
  <img src="assets/stack-2026-gdgoc-itb-3.jpeg" alt="Lighthouse Team Utopia at STACK 2026 GDGoC ITB auditorium" width="32%" />
</p>

---

## Organization Description

Lighthouse connects students, lab assistants, a group-scoped backend, and a grounded AI service in one practicum workflow: assistants record native software steps during demonstrations, students press `Alt+L` whenever they get stuck to get contextual guidance beside their cursor, and students always keep control of their own mouse and keyboard.

---

## Repositories

| Repo | Stack | Description |
| --- | --- | --- |
| [LightHouse-App](https://github.com/LightHoouse/LightHouse-App) | Electron / TypeScript / Windows UI Automation / NSIS | Desktop cursor companion, native step recorder, classroom islands, and Windows installer |
| [LightHosue-Backend](https://github.com/LightHoouse/LightHosue-Backend) | Node.js / TypeScript / MongoDB / EMQX MQTT | Group-scoped API for recordings, steps, snapshots, AI guide routing, acknowledgments, and MQTT gateway |
| [LightHouse-AI](https://github.com/LightHoouse/LightHouse-AI) | Python / FastAPI / Pydantic / Multilingual E5 / XGBoost | Grounded retrieval, step ranking, and guide command generation without inventing selectors or coordinates |
| [Lighthouse-Landing](https://github.com/LightHoouse/Lighthouse-Landing) | React 19 / Vite / TypeScript / Tailwind CSS v4 / Motion | Product landing page with interactive page guide cursor, live at [lighthousee.my.id](https://lighthousee.my.id) |

---

## Features

- **Guide Cursor beside Your Work** - students press `Alt+L` to ask questions and see a non-blocking blue guide cursor point directly to the next control without clicking for them
- **Native Step Recording** - assistants record accessible controls across desktop applications via Windows UI Automation (`uia`) and macOS Accessibility (`ax`), and share them as portable `.lighthouse` files
- **Grounded AI Retrieval** - the AI service retrieves candidate recorded steps from the active group recording and selects verified references instead of inventing selectors or coordinates
- **Classroom & Group Sessions** - assistants create expiring class groups with join codes, manage prompt limits, pause questions, and toggle Exam Lock
- **Status Islands & Progress View** - compact floating islands let students track the next step and let assistants see classroom bottlenecks without leaving the demo
- **Live Target Resolution** - resolves recorded controls even when a student's window is moved or resized, with acknowledgement feedback back to the backend
- **Automated Verification & Releases** - Windows installers are published through GitHub Releases with `SHA256SUMS.txt` only after source and packaged desktop checks pass

---

## Architecture

```txt
LightHouse-App (Student & Assistant Desktop)
      |
      v
LightHosue-Backend (HTTPS API & MQTT Gateway)
      |
      +--> MongoDB (Groups, Recordings, Steps, Acks)
      |
      +--> EMQX MQTT Broker (Per-student Guide Topics)
      |
      +--> LightHouse-AI (FastAPI Retrieval & Step Selection)

Lighthouse-Landing (Static Web App at lighthousee.my.id)
```

**Desktop** - Electron, TypeScript, Windows UI Automation, native NSIS installer

**Backend** - Node.js, TypeScript, MongoDB, EMQX MQTT, Bearer member tokens

**AI Service** - Python 3.11+, FastAPI, Pydantic, Multilingual E5 embeddings, XGBoost ranker, OpenAI-compatible provider

**Landing Page** - React 19, Vite, TypeScript, Tailwind CSS v4, Motion

**Deployment** - Backend, AI service, and landing page deployed via Docker and Coolify; desktop builds distributed through GitHub Releases

---

## Main Roles

| Role | Purpose |
| --- | --- |
| Student | Join a class with a group code, press `Alt+L` when stuck, and follow the on-screen guide cursor at their own pace |
| Lab Assistant | Record live demonstrations, share `.lighthouse` recordings, monitor class progress, and control prompt limits or Exam Lock |
| AI & Backend | Scope recordings per group, retrieve and rank relevant recorded steps, and return guide-only target locators |

---

## Live Links

| Service | URL |
| --- | --- |
| Landing Page | `https://lighthousee.my.id` |
| Backend Health | `https://lighthouse-be.yanzz.dev/health` |
| Windows Installer | [Latest Release](https://github.com/LightHoouse/LightHouse-App/releases/latest) |

---

## Team Utopia

Built by **Calvin Wu**, **Williams Sandjaya**, **Vallerie Anne Jose**, and **Andrian Pratama** for the *Smarter Campus and Learning* case at STACK 2026 (GDGoC ITB).

---

## Getting Started

See the setup guide in each repository:

- [Desktop App Setup](https://github.com/LightHoouse/LightHouse-App#development)
- [Backend Setup](https://github.com/LightHoouse/LightHosue-Backend#local-setup)
- [AI Service Setup](https://github.com/LightHoouse/LightHouse-AI#run-offline)
- [Landing Page Setup](https://github.com/LightHoouse/Lighthouse-Landing#develop)
