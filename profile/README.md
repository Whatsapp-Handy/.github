<div align="center">
  <img src="./logo.png" width="140" alt="WhatsApp Handy" />

  <h1>WhatsApp Handy</h1>

  <p>
    <b>Internal CRM for the TecnoPrints team — built on top of WhatsApp.</b><br/>
    Native mobile, web dashboard, and the backend that drives the WhatsApp session.
  </p>

  <p>
    <a href="https://github.com/Whatsapp-Handy/backend"><img alt="backend" src="https://img.shields.io/badge/backend-Node%20%2B%20Express-22c55e?style=flat-square"/></a>
    <a href="https://github.com/Whatsapp-Handy/web"><img alt="web" src="https://img.shields.io/badge/web-React%20%2B%20Vite-3b82f6?style=flat-square"/></a>
    <a href="https://github.com/Whatsapp-Handy/mobile"><img alt="mobile" src="https://img.shields.io/badge/mobile-Expo%20%2B%20RN-a855f7?style=flat-square"/></a>
  </p>
</div>

---

## What is this?

The TecnoPrints team runs their customer pipeline through WhatsApp — quotes, payments, file handoff, build progress. Off-the-shelf CRMs don't fit because the source of truth is the chat itself, not a separate database. **WhatsApp Handy** is the answer:

- A real WhatsApp session driven by [whatsapp-web.js](https://wwebjs.dev/) so the team can send/receive on the company number from any device.
- Every message is normalized and persisted with media in Cloudflare R2.
- Orders, customer notes, and a per-chat order panel live alongside the conversation.
- AI summaries + Q&A over a specific chat for context-recall.
- Native mobile app for the team in the field.

## The three repos

| Repo | Stack | Deploys to | Purpose |
| --- | --- | --- | --- |
| [`backend`](https://github.com/Whatsapp-Handy/backend) | Node 20, Express, MongoDB, Socket.IO, whatsapp-web.js | Railway | WhatsApp session driver, REST API, real-time stream, cron alerts (Felipe + unanswered chats) |
| [`web`](https://github.com/Whatsapp-Handy/web) | React 18, Vite, Tailwind | Vercel | Team dashboard: chat UI, order pipeline, branded PDF quote generator, BambuFarm admin metrics |
| [`mobile`](https://github.com/Whatsapp-Handy/mobile) | Expo SDK 55, React Native, expo-router, Zustand | EAS (manual) | iOS/Android client for agents on the move |

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        Mobile[📱 Mobile<br/>Expo]
        Web[🖥️ Web<br/>React + Vite]
    end

    subgraph WhatsApp Handy backend
        API[Express REST]
        WS[Socket.IO]
        WW[wwebjs Client]
        Crons[Felipe + Unanswered<br/>cron jobs]
    end

    subgraph External
        WAW[WhatsApp Web]
        Mongo[(MongoDB)]
        R2[(Cloudflare R2)]
        Expo[Expo Push]
        OAI[OpenAI]
    end

    Mobile -->|HTTPS| API
    Mobile <-.->|Socket.IO| WS
    Web -->|HTTPS| API
    Web <-.->|Socket.IO| WS

    API --> Mongo
    API --> R2
    API --> WW
    WS --> Mongo

    WW <-->|Puppeteer| WAW
    WW --> Mongo
    WW --> R2
    WW -->|new_message events| WS

    Crons --> WW
    Crons --> Mongo

    API -->|polish-text<br/>summaries| OAI
    WS -->|push triggers| Expo
    Expo -.->|APNs/FCM| Mobile
```

## How a single message flows

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant WW as WhatsApp Web<br/>(wwebjs)
    participant Backend
    participant Mongo
    participant R2
    participant Web
    participant Mobile

    Customer->>WW: sends message
    WW->>Backend: message_create event
    Backend->>R2: upload media (if any)
    Backend->>Mongo: save ChatMessage
    par Real-time fan-out
        Backend->>Web: socket.io: new_message
        Backend->>Mobile: Expo Push (1:1 only)
    and Side-effects
        Backend->>Backend: applyCrm()<br/>find/create Customer
        Backend->>Backend: applyWelcomeFlow()<br/>first-message blast
        Backend->>Backend: applyOutOfHours()<br/>after-hours auto-reply
        Backend->>Backend: auto-attach to open AdminOrder
    end
```

## Order pipeline

```mermaid
stateDiagram-v2
    [*] --> negociacion: chat starts
    negociacion --> revision_pendiente_felipe: needs Felipe's review
    revision_pendiente_felipe --> negociacion: Felipe sends back
    revision_pendiente_felipe --> pago_pendiente: approved
    negociacion --> pago_pendiente: quote sent + accepted
    pago_pendiente --> desarrollo: payment received
    desarrollo --> completado: delivered
    completado --> [*]
```

## Recurring alerts

| Cron | Cadence | What it does | Toggle |
| --- | --- | --- | --- |
| Felipe alerts | every 30 min | DMs Felipe Rincón a chat link for every order parked in `revision_pendiente_felipe` | always on |
| Unanswered chats | every 10 min | Pings the Tecnoprints group for any 1:1 chat with an inbound message > 10 min old and no team reply | `AlertConfig.unansweredAlertsEnabled` |

## Local development

Each repo has a `Quick start` block in its README. Typical setup:

```bash
# Terminal 1 — backend
git clone https://github.com/Whatsapp-Handy/backend && cd backend
npm install && cp .env.example .env  # fill in MONGODB_URI + R2 + OPENAI keys
npm run dev

# Terminal 2 — web
git clone https://github.com/Whatsapp-Handy/web && cd web
npm install && cp .env.example .env.local
npm run dev

# Terminal 3 — mobile (separate machine ideally)
git clone https://github.com/Whatsapp-Handy/mobile && cd mobile
npm install --legacy-peer-deps
npm start  # press 'i' for iOS sim
```

## Tests

| Repo | Framework | Suites | Tests |
| --- | --- | --- | --- |
| backend | Jest | 7 | 89 |
| web | Vitest + Testing Library | 1 | 7 |
| mobile | Jest + jest-expo | 1 | 24 |

CI runs on every push and PR — green required for merges to `main`.

## Project board

Cross-repo issue / PR / roadmap tracking lives at the [WhatsApp Handy project board](https://github.com/users/Harkor421/projects/1). Anything opened in any of the three repos can be added with a click and lands in the same kanban.

## License

Private — internal TecnoPrints project. See each repo for the full notice.
