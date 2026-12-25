# Deniz Can Cabbar

I am a software engineer. I design, build and run production systems with AI coding agents, and I build the guardrails around those agents.

I work from principles rather than from a particular stack: data modelling, state and concurrency, failure handling, boundaries between modules, and how a system is deployed and observed. The languages and tools on this page are what I have worked with, not the limit of what I take on. A new language, framework or cloud is a new interface over the same ideas.

I have been writing software and designing games professionally since 2020. I am the lead developer and event manager at an event experience agency, where I have worked since 2018, so most of what I build is used live, in front of people, with no second take.

Antalya, Türkiye · [Upwork](https://www.upwork.com/freelancers/~014458f23939f4a529)

Almost all of this work is commercial, so the repositories are private and product and client names are left out. This page describes how the systems are built. On a call I can show enough of the code and the running systems for you to judge how I work.

**17 repositories · 5,200+ commits since February 2026 · used live by clients 30+ times since September 2026, none stopped**

## How I work with AI coding agents

The code is written by AI coding agents: Claude Code, Codex and Gemini. The architecture, the main decisions and the final review are mine: nothing goes live until I have reviewed it and signed off.

The usual path of a change: written acceptance criteria, a failing test first, the implementation, for changes that affect behaviour an independent review by a different model than the one that wrote it, my own review, then merge and proof that the deployed version is the merged commit.

Gates run on the agents' actions before they take effect; which ones apply depends on the repository and the kind of change.

<sub>Diagrams on this page are drawn by GitHub in a web browser. The GitHub mobile app shows them as code.</sub>

<details>
<summary><b>The gates in detail</b></summary>

```mermaid
flowchart LR
    A[Agent wants to act] --> H{Gate}
    H -- passes --> R[Action runs]
    H -- fails --> S[Stopped, with the reason<br/>and how to fix it]
    S --> A
    R --> L[(Log)]
    S --> L
    L --> C[Scorecard]
```

| Gate | Runs in | What it does |
|---|---|---|
| Review gate | Claude Code, Codex | Blocks a merge unless the PR's latest commit is named in a review line. Approval is tied to a commit; anything pushed afterwards is not approved. |
| PR body gate | Claude Code, Gemini | Runs each repository's own PR check before the PR is created, instead of failing in CI afterwards. |
| Closing-keyword check | Claude Code, Codex, Gemini | Stops "Closes #N" from slipping into a sentence and closing the wrong issue. Built after finding the mistake at least seven times in 1,362 merged PRs. |
| Memory gate | Claude Code, Codex, Gemini | Validates what agents write to shared memory against a schema. Secrets are rejected, not redacted. |
| Issue history | Claude Code, Codex, Gemini | When a task mentions an issue, the agent first gets its state and the PRs that already reference it. |
| Doc lint | Command line | Measures drift between documentation and the actual state of the repositories. Read-only. |
| Scorecard | Command line | Periodic measurement of how often each gate fired and how work was routed between models. Read-only. |

Two limits, stated plainly. The review gate checks that a review line names the latest commit; it cannot check how good the review was. Routing work between models is a written rule that the scorecard measures; no gate enforces it.

The gates are TypeScript on Bun, each with its own test suite. They are my own tooling, not company code.

</details>

## How I structure systems

- **Modular monolith first.** One deployable, split into bounded contexts that talk to each other through explicit interfaces. The API and the worker are the same image started in two roles. None of these systems is split into microservices.
- **Hexagonal inside.** Domain and use cases sit in the middle; databases, queues, AI providers and printers sit behind ports. External SDKs live only in adapters, so a provider can be swapped or mocked without touching the domain.
- **Boundaries are checked, not trusted.** Boundary lint rules in the TypeScript products, NetArchTest in the .NET one, import-linter in the Python one.
- **Contracts first where two sides meet.** The device agent's protocol is a written contract with 35 test scenarios that each service implements in its own stack. The character pipeline generates Python, TypeScript and C# types from one JSON Schema. The .NET product generates its TypeScript client from OpenAPI.
- **The smallest infrastructure that does the job.** PostgreSQL as the queue where that is enough, Redis and BullMQ where the workload needs them, SQLite for the small products, flat files where a database would add nothing.
- **Decisions are written down.** The repositories keep architecture decision records, and a rule usually points to the day something went wrong.

## Architecture: four cases

### An LLM assistant with retrieval, on two messaging channels

Users ask questions on WhatsApp and Telegram. Answers come only from published content, and an answer whose numeric claims do not match the retrieved sources is rejected.

```mermaid
flowchart LR
    U([User on WhatsApp or Telegram]) -->|webhook, signature checked| I[(Inbound queue)]
    I --> W[Worker]
    W --> K[Answer step:<br/>published content only]
    K --> V[(PostgreSQL + pgvector<br/>hybrid search)]
    K --> L[LLM chain:<br/>three models, two providers, timeouts]
    K --> G{Numeric claims<br/>match the sources?}
    G -- no --> X[Answer rejected,<br/>fallback reply]
    G -- yes --> O[(Outbound queue)]
    X --> O
    O --> U
    OP([Operator console]) --> API[HTTP API + Socket.IO]
    API --> V
```

Built with Node.js, PostgreSQL with pgvector, BullMQ, Redis and Socket.IO. The schema has 156 migrations.

### A paid job that is safe to retry

A job that includes a paid external call. The connection can drop, the worker can crash, and the user can press the button twice.

```mermaid
sequenceDiagram
    participant C as Client app
    participant A as API
    participant S as Object storage
    participant D as PostgreSQL + queue
    participant W as Worker
    participant P as Paid provider
    C->>A: Send (request id, input)
    A->>S: Store input first
    A->>D: Job row + queue entry, one transaction
    A-->>C: Accepted (same id returns the same job)
    W->>D: Claim job with a lease
    W->>P: Submit once, keep the provider's ticket
    Note over W,P: Outcome unknown? Do not resubmit.<br/>Ask for status by ticket.
    W->>S: Result
    W->>D: Ready
    C->>A: Poll until ready
```

Built with TypeScript, Hono, PostgreSQL, pg-boss and S3-compatible object storage.

### At-most-once dispatch to a device agent

A job sent to a physical device cannot be taken back, so the same job must not happen twice.

```mermaid
sequenceDiagram
    participant O as Operator
    participant S as Service (one of seven)
    participant A as Device agent
    participant R as Local receipt
    participant X as Device driver
    O->>S: Approves the agent with the code shown on its screen
    loop Every few seconds
        A->>S: Next job?
    end
    S-->>A: Job and file
    A->>R: Write receipt as "uncertain"
    A->>X: Hand the job to the device
    A->>S: Result: submitted
    Note over A,R: If the agent dies after the receipt is written,<br/>the job stays "uncertain" and is never repeated on its own.
```

### One contract, seven services

The agent above serves seven services written in different stacks. They share no code with it: each one implements the same written contract.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460}}}%%
flowchart LR
    P["Seven services, each with its own server and stack<br/>TypeScript on Node.js and Bun · C# on .NET"]
    S[Device agent<br/>Windows PC] -->|pulls jobs over HTTPS<br/>contract v1, 35 test scenarios| P
    S --> R[(Receipts on local disk)]
    S --> D1[Device A]
    S --> D2[Device B]
```

## What I pay attention to

- **Paid calls are gated and bounded.** Live AI needs two switches: the provider and a separate written approval. Mock is the default; without the second switch a service refuses to boot or answers 503. In one pipeline a submission with an unknown outcome is never sent again. Elsewhere retries are capped at three, and two products reconnect to an already paid job by its request id instead of paying for a new one.
- **One request, one job.** Requests carry an id created on the device. In one pipeline the job row and its queue entry are written in one transaction; the same id with the same input returns the same job, and with different input it is rejected. Three other systems apply the same idea with their own keys.
- **"Sent" is not "printed".** The interface says what the system knows. The device agent writes a receipt before it hands a page to the printer driver. Tested by killing the process mid-send: the page did not print a second time.
- **Derivatives on screen, originals for delivery.** Lists and galleries serve images sized for the box they appear in. Downloads, prints and AI input come from the original.
- **Guest media is private.** It never enters a shared cache or CDN. Retention is set per product and media type, from raw input deleted as soon as the result is ready to results kept for 60 days. Not every product deletes automatically: in two of them deletion is still an operator's action.
- **The event comes first.** On an event day the working flow is protected: no unrelated deploys, no migrations. What the event itself asks for is built and shipped while it is running.
- **Rules are enforced by a machine, not by a document.** Module boundaries are checked by lint or architecture tests. Dead-code checks (knip) and secret scanning (gitleaks) run where they are set up, which is not every repository yet. A rule without a check is written down as a wish.
- **Green tests are not "done".** Merged, deployed, running the right version, and a correct sheet of paper in someone's hand are four different states. Health endpoints return the commit they were built from.
- **What is deliberately not built is written down.** Most repositories list what they do not have (WebSockets, tenants, offline mode) and the condition that would change that.

## Stack so far

What I have worked with, not the limit of what I take on.

Languages: <img src="https://img.shields.io/badge/TypeScript-24292f?style=flat-square&logo=typescript&logoColor=79A7DA" alt="TypeScript" height="20"> <img src="https://img.shields.io/badge/Python-24292f?style=flat-square&logo=python&logoColor=7DA6C8" alt="Python" height="20"> <img src="https://img.shields.io/badge/C%23-24292f?style=flat-square" alt="C#" height="20"> <img src="https://img.shields.io/badge/PowerShell-24292f?style=flat-square" alt="PowerShell" height="20"> <img src="https://img.shields.io/badge/Rust-24292f?style=flat-square&logo=rust&logoColor=E0A080" alt="Rust" height="20"><br>
Runtimes and backend: <img src="https://img.shields.io/badge/Node.js-24292f?style=flat-square&logo=nodedotjs&logoColor=77AE69" alt="Node.js" height="20"> <img src="https://img.shields.io/badge/Bun-24292f?style=flat-square&logo=bun&logoColor=white" alt="Bun" height="20"> <img src="https://img.shields.io/badge/.NET-24292f?style=flat-square&logo=dotnet&logoColor=A895EA" alt=".NET" height="20"> <img src="https://img.shields.io/badge/NestJS-24292f?style=flat-square&logo=nestjs&logoColor=EE869E" alt="NestJS" height="20"> <img src="https://img.shields.io/badge/Hono-24292f?style=flat-square&logo=hono&logoColor=EA8841" alt="Hono" height="20"> <img src="https://img.shields.io/badge/FastAPI-24292f?style=flat-square&logo=fastapi&logoColor=40B0A6" alt="FastAPI" height="20"><br>
Data and queues: <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/pgvector-24292f?style=flat-square" alt="pgvector" height="20"> <img src="https://img.shields.io/badge/SQLite-24292f?style=flat-square&logo=sqlite&logoColor=8CA7B3" alt="SQLite" height="20"> <img src="https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=FF736A" alt="Redis" height="20"> <img src="https://img.shields.io/badge/BullMQ-24292f?style=flat-square" alt="BullMQ" height="20"> <img src="https://img.shields.io/badge/pg--boss-24292f?style=flat-square" alt="pg-boss" height="20"> <img src="https://img.shields.io/badge/MinIO-24292f?style=flat-square&logo=minio&logoColor=E08C9B" alt="MinIO" height="20"> <img src="https://img.shields.io/badge/S3--compatible%20storage-24292f?style=flat-square" alt="S3-compatible storage" height="20"><br>
AI: <img src="https://img.shields.io/badge/Anthropic-24292f?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic" height="20"> <img src="https://img.shields.io/badge/OpenAI-24292f?style=flat-square" alt="OpenAI" height="20"> <img src="https://img.shields.io/badge/Gemini-24292f?style=flat-square&logo=googlegemini&logoColor=AA98C5" alt="Gemini" height="20"> <img src="https://img.shields.io/badge/fal.ai-24292f?style=flat-square" alt="fal.ai" height="20"><br>
Frontend: <img src="https://img.shields.io/badge/React-24292f?style=flat-square&logo=react&logoColor=61DAFB" alt="React" height="20"> <img src="https://img.shields.io/badge/Next.js-24292f?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" height="20"> <img src="https://img.shields.io/badge/Vite-24292f?style=flat-square&logo=vite&logoColor=BD86FF" alt="Vite" height="20"> <img src="https://img.shields.io/badge/XState-24292f?style=flat-square&logo=xstate&logoColor=white" alt="XState" height="20"><br>
Delivery: <img src="https://img.shields.io/badge/Docker-24292f?style=flat-square&logo=docker&logoColor=909CFF" alt="Docker" height="20"> <img src="https://img.shields.io/badge/GitHub%20Actions-24292f?style=flat-square&logo=githubactions&logoColor=58A6FF" alt="GitHub Actions" height="20"> <img src="https://img.shields.io/badge/Coolify-24292f?style=flat-square&logo=coolify&logoColor=B58AF6" alt="Coolify" height="20"><br>
Games: <img src="https://img.shields.io/badge/Unity-24292f?style=flat-square&logo=unity&logoColor=FFFFFF" alt="Unity" height="20"> <img src="https://img.shields.io/badge/Unreal%20Engine%205-24292f?style=flat-square&logo=unrealengine&logoColor=white" alt="Unreal Engine 5" height="20"> <img src="https://img.shields.io/badge/Godot-24292f?style=flat-square&logo=godotengine&logoColor=7FB2DD" alt="Godot" height="20">

## Games

Game design has been half of my work since 2020. I built a framework in which seven games share one manifest contract, with scoring and prize logic decided on the server. I am also building my own game in Godot, with the game logic written in Rust. It is still a prototype.

## Field record

<details>
<summary><b>Where these systems have run, and the full list of what I have shipped</b></summary>

### Where it has run

After seven pilot runs in early September 2026, these systems have been live at 30+ client events. None of them was stopped or cancelled, and what clients asked for mid-event was built and shipped while the event ran. Some of them:

| When | Setting | What ran |
|---|---|---|
| 10–11 September | Two-day event, one of the pilots | Several products in parallel, sharing printers: a portrait kiosk, a zodiac portrait booth, a storybook kiosk, a drawing-to-stage kiosk and a photo-to-character game. One of the booths alone: 171 sessions, 156 guests left with a printed card. |
| September | Health awareness day | Photo kiosk: 344 photo jobs at one event. |
| October, November | Pharmaceutical company stands | Photo kiosk with keepsake products: keychains and mugs printed from guest photos. |
| November | Public-sector stand at an international conference | Green-screen video booth. |
| November | Trade-show stand | Lead-capture mini-game with a leaderboard. |

Print routing is per kiosk and product, built for setups such as three kiosks sharing one printer or five kiosks across three printers.

### What I have shipped

| System | What happens | Built with |
|---|---|---|
| Event photo kiosk | Guest photo is transformed by AI according to the event's templates, then delivered by QR, as a single print or on multi-guest keepsake print sheets. Several capture flows share one core | <img src="https://img.shields.io/badge/TypeScript-24292f?style=flat-square&logo=typescript&logoColor=79A7DA" alt="TypeScript" height="20"> <img src="https://img.shields.io/badge/React-24292f?style=flat-square&logo=react&logoColor=61DAFB" alt="React" height="20"> <img src="https://img.shields.io/badge/XState-24292f?style=flat-square&logo=xstate&logoColor=white" alt="XState" height="20"> <img src="https://img.shields.io/badge/Hono-24292f?style=flat-square&logo=hono&logoColor=EA8841" alt="Hono" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/pg--boss-24292f?style=flat-square" alt="pg-boss" height="20"> <img src="https://img.shields.io/badge/S3%20%28Garage%29-24292f?style=flat-square" alt="S3 (Garage)" height="20"> <img src="https://img.shields.io/badge/sharp-24292f?style=flat-square&logo=sharp&logoColor=99CC00" alt="sharp" height="20"> |
| Caricature head print kiosk | Tablet photo becomes an AI caricature head, laid out on a cut-ready 10x15 sheet | <img src="https://img.shields.io/badge/Bun-24292f?style=flat-square&logo=bun&logoColor=white" alt="Bun" height="20"> <img src="https://img.shields.io/badge/Hono-24292f?style=flat-square&logo=hono&logoColor=EA8841" alt="Hono" height="20"> <img src="https://img.shields.io/badge/SQLite-24292f?style=flat-square&logo=sqlite&logoColor=8CA7B3" alt="SQLite" height="20"> <img src="https://img.shields.io/badge/sharp-24292f?style=flat-square&logo=sharp&logoColor=99CC00" alt="sharp" height="20"> <img src="https://img.shields.io/badge/S3%20%28Garage%29-24292f?style=flat-square" alt="S3 (Garage)" height="20"> |
| Sticker and typographic portrait kiosk | Selfie becomes a ten-sticker pack, or a typographic portrait built from three words the guest picks | <img src="https://img.shields.io/badge/Bun-24292f?style=flat-square&logo=bun&logoColor=white" alt="Bun" height="20"> <img src="https://img.shields.io/badge/Hono-24292f?style=flat-square&logo=hono&logoColor=EA8841" alt="Hono" height="20"> <img src="https://img.shields.io/badge/SQLite-24292f?style=flat-square&logo=sqlite&logoColor=8CA7B3" alt="SQLite" height="20"> <img src="https://img.shields.io/badge/XState-24292f?style=flat-square&logo=xstate&logoColor=white" alt="XState" height="20"> <img src="https://img.shields.io/badge/MinIO-24292f?style=flat-square&logo=minio&logoColor=E08C9B" alt="MinIO" height="20"> <img src="https://img.shields.io/badge/Telegram%20Bot%20API-24292f?style=flat-square&logo=telegram&logoColor=31AAE5" alt="Telegram Bot API" height="20"> |
| Zodiac portrait card booth | Birth date and photo become a printed zodiac portrait card; QR and email delivery | <img src="https://img.shields.io/badge/NestJS-24292f?style=flat-square&logo=nestjs&logoColor=EE869E" alt="NestJS" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/Drizzle-24292f?style=flat-square&logo=drizzle&logoColor=C5F74F" alt="Drizzle" height="20"> <img src="https://img.shields.io/badge/BullMQ-24292f?style=flat-square" alt="BullMQ" height="20"> <img src="https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=FF736A" alt="Redis" height="20"> <img src="https://img.shields.io/badge/MinIO-24292f?style=flat-square&logo=minio&logoColor=E08C9B" alt="MinIO" height="20"> <img src="https://img.shields.io/badge/sharp-24292f?style=flat-square&logo=sharp&logoColor=99CC00" alt="sharp" height="20"> |
| Storybook kiosk | Guest details and an optional photo become a personalised, illustrated storybook; digital copy by QR and email, printed book to order | <img src="https://img.shields.io/badge/NestJS-24292f?style=flat-square&logo=nestjs&logoColor=EE869E" alt="NestJS" height="20"> <img src="https://img.shields.io/badge/Prisma-24292f?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/BullMQ-24292f?style=flat-square" alt="BullMQ" height="20"> <img src="https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=FF736A" alt="Redis" height="20"> <img src="https://img.shields.io/badge/MinIO-24292f?style=flat-square&logo=minio&logoColor=E08C9B" alt="MinIO" height="20"> <img src="https://img.shields.io/badge/Socket.IO-24292f?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" height="20"> <img src="https://img.shields.io/badge/react--pdf-24292f?style=flat-square" alt="react-pdf" height="20"> |
| Drawing-to-stage kiosk | A child's drawing is turned into finished artwork and shown on the stage screen after moderation | <img src="https://img.shields.io/badge/NestJS-24292f?style=flat-square&logo=nestjs&logoColor=EE869E" alt="NestJS" height="20"> <img src="https://img.shields.io/badge/Prisma-24292f?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/BullMQ-24292f?style=flat-square" alt="BullMQ" height="20"> <img src="https://img.shields.io/badge/MinIO-24292f?style=flat-square&logo=minio&logoColor=E08C9B" alt="MinIO" height="20"> <img src="https://img.shields.io/badge/Socket.IO-24292f?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" height="20"> <img src="https://img.shields.io/badge/PWA-24292f?style=flat-square&logo=pwa&logoColor=B593E6" alt="PWA" height="20"> |
| Rentable caricature kiosk system | An entitlement gate (coupon or event code; without one the camera does not open), then photo, caricature, 10x15 print and QR; admin panel, tenant scope enforced on the server | <img src="https://img.shields.io/badge/C%23-24292f?style=flat-square" alt="C#" height="20"> <img src="https://img.shields.io/badge/.NET%2010-24292f?style=flat-square&logo=dotnet&logoColor=A895EA" alt=".NET 10" height="20"> <img src="https://img.shields.io/badge/ASP.NET%20Core-24292f?style=flat-square" alt="ASP.NET Core" height="20"> <img src="https://img.shields.io/badge/EF%20Core-24292f?style=flat-square" alt="EF Core" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/Wolverine%20outbox-24292f?style=flat-square" alt="Wolverine outbox" height="20"> <img src="https://img.shields.io/badge/MinIO-24292f?style=flat-square&logo=minio&logoColor=E08C9B" alt="MinIO" height="20"> <img src="https://img.shields.io/badge/NetVips-24292f?style=flat-square" alt="NetVips" height="20"> <img src="https://img.shields.io/badge/ONNX%20Runtime-24292f?style=flat-square&logo=onnx&logoColor=73A5F5" alt="ONNX Runtime" height="20"> <img src="https://img.shields.io/badge/React-24292f?style=flat-square&logo=react&logoColor=61DAFB" alt="React" height="20"> |
| Live AI drawing booth | The guest draws on a touch screen and the AI re-renders the drawing every few seconds | <img src="https://img.shields.io/badge/React-24292f?style=flat-square&logo=react&logoColor=61DAFB" alt="React" height="20"> <img src="https://img.shields.io/badge/Canvas%202D-24292f?style=flat-square" alt="Canvas 2D" height="20"> <img src="https://img.shields.io/badge/Node.js-24292f?style=flat-square&logo=nodedotjs&logoColor=77AE69" alt="Node.js" height="20"> <img src="https://img.shields.io/badge/flat--file%20storage-24292f?style=flat-square" alt="flat-file storage" height="20"> |
| Green-screen video booth | Kiosk records, server keys the background out, guest downloads by QR | <img src="https://img.shields.io/badge/Node.js-24292f?style=flat-square&logo=nodedotjs&logoColor=77AE69" alt="Node.js" height="20"> <img src="https://img.shields.io/badge/Hono-24292f?style=flat-square&logo=hono&logoColor=EA8841" alt="Hono" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/FFmpeg-24292f?style=flat-square&logo=ffmpeg&logoColor=73B577" alt="FFmpeg" height="20"> <img src="https://img.shields.io/badge/MediaRecorder-24292f?style=flat-square" alt="MediaRecorder" height="20"> <img src="https://img.shields.io/badge/WebGL-24292f?style=flat-square&logo=webgl&logoColor=D69999" alt="WebGL" height="20"> <img src="https://img.shields.io/badge/IndexedDB-24292f?style=flat-square" alt="IndexedDB" height="20"> |
| Print station | One Windows program per print PC; every printing product talks to it over the same contract | <img src="https://img.shields.io/badge/PowerShell%205.1-24292f?style=flat-square" alt="PowerShell 5.1" height="20"> <img src="https://img.shields.io/badge/WinForms-24292f?style=flat-square" alt="WinForms" height="20"> <img src="https://img.shields.io/badge/System.Drawing-24292f?style=flat-square" alt="System.Drawing" height="20"> <img src="https://img.shields.io/badge/DPAPI-24292f?style=flat-square" alt="DPAPI" height="20"> |
| Event assistant and operator console | Guests ask about the programme on WhatsApp or Telegram; operators run campaigns, live Q&A, polls and the stage screen. Used at one event in April 2026 and developed further since | <img src="https://img.shields.io/badge/Node.js-24292f?style=flat-square&logo=nodedotjs&logoColor=77AE69" alt="Node.js" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/pgvector-24292f?style=flat-square" alt="pgvector" height="20"> <img src="https://img.shields.io/badge/BullMQ-24292f?style=flat-square" alt="BullMQ" height="20"> <img src="https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=FF736A" alt="Redis" height="20"> <img src="https://img.shields.io/badge/MinIO-24292f?style=flat-square&logo=minio&logoColor=E08C9B" alt="MinIO" height="20"> <img src="https://img.shields.io/badge/Socket.IO-24292f?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" height="20"> <img src="https://img.shields.io/badge/Next.js-24292f?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" height="20"> <img src="https://img.shields.io/badge/Vite-24292f?style=flat-square&logo=vite&logoColor=BD86FF" alt="Vite" height="20"> |
| Photo-to-game-character pipeline | Backend that turns a guest photo into a 2D character pack for a two-player Unity game played with phones as controllers. The Unity client and the controller relay are written by a second developer on the team | <img src="https://img.shields.io/badge/Python-24292f?style=flat-square&logo=python&logoColor=7DA6C8" alt="Python" height="20"> <img src="https://img.shields.io/badge/FastAPI-24292f?style=flat-square&logo=fastapi&logoColor=40B0A6" alt="FastAPI" height="20"> <img src="https://img.shields.io/badge/SQLAlchemy-24292f?style=flat-square&logo=sqlalchemy&logoColor=E98473" alt="SQLAlchemy" height="20"> <img src="https://img.shields.io/badge/Alembic-24292f?style=flat-square" alt="Alembic" height="20"> <img src="https://img.shields.io/badge/procrastinate-24292f?style=flat-square" alt="procrastinate" height="20"> <img src="https://img.shields.io/badge/OpenCV-24292f?style=flat-square&logo=opencv&logoColor=A595F2" alt="OpenCV" height="20"> <img src="https://img.shields.io/badge/Pillow-24292f?style=flat-square" alt="Pillow" height="20"> <img src="https://img.shields.io/badge/Unity-24292f?style=flat-square&logo=unity&logoColor=FFFFFF" alt="Unity" height="20"> |
| Trade-show mini-game framework | Seven games behind one manifest contract; lead capture; prize quotas decided on the server | <img src="https://img.shields.io/badge/Bun-24292f?style=flat-square&logo=bun&logoColor=white" alt="Bun" height="20"> <img src="https://img.shields.io/badge/Hono-24292f?style=flat-square&logo=hono&logoColor=EA8841" alt="Hono" height="20"> <img src="https://img.shields.io/badge/SQLite-24292f?style=flat-square&logo=sqlite&logoColor=8CA7B3" alt="SQLite" height="20"> <img src="https://img.shields.io/badge/React-24292f?style=flat-square&logo=react&logoColor=61DAFB" alt="React" height="20"> <img src="https://img.shields.io/badge/Zod-24292f?style=flat-square&logo=zod&logoColor=66A1FF" alt="Zod" height="20"> |
| Online store | Storefront, checkout, operator panel and a custom payment provider | <img src="https://img.shields.io/badge/Medusa%20v2-24292f?style=flat-square&logo=medusa&logoColor=white" alt="Medusa v2" height="20"> <img src="https://img.shields.io/badge/Next.js-24292f?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" height="20"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=849EEC" alt="PostgreSQL" height="20"> <img src="https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=FF736A" alt="Redis" height="20"> <img src="https://img.shields.io/badge/S3%20%28Garage%29-24292f?style=flat-square" alt="S3 (Garage)" height="20"> |

AI, deployment and CI: <img src="https://img.shields.io/badge/fal.ai-24292f?style=flat-square" alt="fal.ai" height="20"> <img src="https://img.shields.io/badge/Anthropic-24292f?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic" height="20"> <img src="https://img.shields.io/badge/OpenAI-24292f?style=flat-square" alt="OpenAI" height="20"> <img src="https://img.shields.io/badge/Gemini-24292f?style=flat-square&logo=googlegemini&logoColor=AA98C5" alt="Gemini" height="20"> <img src="https://img.shields.io/badge/Docker-24292f?style=flat-square&logo=docker&logoColor=909CFF" alt="Docker" height="20"> <img src="https://img.shields.io/badge/Coolify-24292f?style=flat-square&logo=coolify&logoColor=B58AF6" alt="Coolify" height="20"> <img src="https://img.shields.io/badge/GitHub%20Actions-24292f?style=flat-square&logo=githubactions&logoColor=58A6FF" alt="GitHub Actions" height="20">

AI image generation runs through fal.ai. Text and vision go to Anthropic, OpenAI and Gemini behind a fallback chain. Server products are deployed as Docker containers on Coolify. CI runs only the checks the changed part needs, and about half the repositories scan for secrets with gitleaks.

</details>
