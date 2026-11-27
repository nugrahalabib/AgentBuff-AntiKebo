<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="100%" alt="AntiKebo. An alarm that keeps ringing, scolding and messaging you until you solve a challenge on screen."></picture>

<p align="center"><a href="#getting-started">Getting started</a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a></p>

## Overview

AntiKebo is an alarm app for people who sleep through ordinary alarms. When it rings, a loud alarm sound, a scolding voice, a giant agenda title, chat messages from the user's own AgentBuff agent, push notifications and, if connected, smart lights all start at the same second. They stop only when a challenge is answered on screen.

Phone alarms are easy to snooze or swipe away half asleep. AntiKebo keeps one source of truth on the server: answering on any device stops every device, every message and every light together, and nothing else can stop it. There is no button, API route or chat command that silences a ringing alarm.

It runs as a web app that a phone or tablet can turn into a desk clock, plus a Windows app whose alarm window cannot be closed. Everything the web app can do can also be done by chatting with the user's AgentBuff agent over MCP.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/features-dark.svg"><img src="docs/readme/features-light.svg" width="100%" alt="What AntiKebo does: Everything at second zero, Challenges that always end, Messages from your own agent, Desk clock mode, Windows app that stays open, Commitment mode, Smart lights, optional, Run it from chat."></picture>

## Why it exists

AntiKebo ("anti sleeping like a buffalo") is an alarm for people who sleep through ordinary alarms. When it rings, sound, a scolding voice, a giant agenda title, chat messages from the user's own AgentBuff agent, push notifications and optional smart lights start at the same second, and they stop only when a challenge is solved on screen. It runs as a web app that turns a phone or tablet into a desk clock, plus a Windows app whose alarm window cannot be closed. Nugraha Labib Mujaddid designed and built it as an app for the AgentBuff marketplace.

A phone alarm stops with one tap. People who sleep deeply snooze or dismiss it without really waking up, and miss early meetings, classes or prayers.

Common workarounds are weak. Snooze needs no effort, closing the alarm screen ends everything, and wake-up spam that asks an AI agent to write each message is slow, spends AI tokens on every message and can be refused.

A web page also cannot keep ringing once its tab is closed. AntiKebo states this limit openly and covers it with a Windows app that holds its own schedule, a desk clock mode for phones, and chat messages and notifications that keep coming from outside the device.

| Who | What they do with it |
| --- | --- |
| **Sleeper** | Sets alarms with an agenda, keeps a phone or PC on standby overnight, and answers a challenge to stop the alarm. |
| **The user's AgentBuff agent** | Creates, changes and reviews alarms over MCP. It can never stop a ringing alarm; it sends a link to the alarm screen instead. |
| **Standby device** | The Windows app or a phone in desk clock mode keeps the next 24 hours of alarms and rings on its own timer, even if the server event is late. |
| **AgentBuff platform** | Signs the user in, answers whether the user still has access, lists the agent's chat channels, sends messages and makes the voice clips. |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/before-after-dark.svg"><img src="docs/readme/before-after-light.svg" width="100%" alt="Before and after"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/journey-dark.svg"><img src="docs/readme/journey-light.svg" width="100%" alt="How it works, step by step"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/value-dark.svg"><img src="docs/readme/value-light.svg" width="100%" alt="What it changes"></picture>

## Tour

### 1. Landing and onboarding

The landing page explains the promise in one line and sends people to sign in with AgentBuff. The first sign-in starts a six step onboarding that can be skipped step by step and repeated later from Settings.

- Sign in only with AgentBuff (OpenID Connect), with an access check on every page, API call, MCP call and device
- Pick a scolding character and hear a sample line with the user's nickname
- Detects the device and offers the Windows app on a PC or desk clock mode on a phone
- Chat channels come from the user's AgentBuff agent and are ticked, not configured
- Ends with a test alarm one minute later

<img src="docs/readme/screens/01-landing.jpg" width="100%" alt="Landing page of the web app.">

<sub>Landing page of the web app.</sub>

<p><img src="docs/readme/screens/02-onboarding-phone.jpg" width="100%" alt="Onboarding on a phone: scolding character, standby device and chat channels."></p>

<sub>Onboarding on a phone: scolding character, standby device and chat channels.</sub>

### 2. Alarms

Home shows the next alarm with a countdown, which standby devices are ready, and the other alarms. One sheet edits everything about an alarm, from the time wheel to smart light rules.

- Repeat rules: once, daily, weekdays, weekends, chosen days, every N weeks, monthly on a date or on the Nth weekday
- Optional silence on Indonesian national holidays, with yearly holiday data in the repo
- Agenda title and detail are shown huge when the alarm rings
- Challenge type, level, answers in a row, snooze allowance, chat channels and per device light rules
- Skip once, duplicate, save as template, or run a test alarm one minute later
- Light and dark themes

<img src="docs/readme/screens/03-home.jpg" width="100%" alt="Home with the next alarm, ready devices and other alarms.">

<sub>Home with the next alarm, ready devices and other alarms.</sub>

<p><img src="docs/readme/screens/04-alarm-editor.jpg" width="49%" alt="Alarm editor: time and repeat, character and challenge, chat channels and smart lights."> <img src="docs/readme/screens/17-dark-theme.jpg" width="49%" alt="Home in the dark theme."></p>

<sub>Left: Alarm editor: time and repeat, character and challenge, chat channels and smart lights. · Right: Home in the dark theme.</sub>

### 3. Ringing and challenges

The ringing screen puts the agenda title first and shows the challenge at once, with no extra tap. Scolding lines scroll under the title while the voice plays between alarm sounds.

- Arithmetic in three levels, remember six digits, type a sentence, scan a QR code, or arithmetic then QR
- A wrong answer gives a new question; three wrong in a row drop one level
- Snooze is limited and each snooze needs a light question
- Answers are checked on the server and stop every device, message and light together
- "Still awake?" appears a few minutes later; no tap rings the alarm again without snooze

<img src="docs/readme/screens/05-ringing.jpg" width="100%" alt="Ringing screen with the agenda and a hard arithmetic question.">

<sub>Ringing screen with the agenda and a hard arithmetic question.</sub>

<p><img src="docs/readme/screens/06-new-question.jpg" width="49%" alt="A wrong answer brings a new question of the same level."> <img src="docs/readme/screens/07-still-awake.jpg" width="49%" alt="The &quot;Still awake?&quot; check with its countdown."></p>

<sub>Left: A wrong answer brings a new question of the same level. · Right: The "Still awake?" check with its countdown.</sub>

### 4. Standby devices

An alarm is strongest when a device stays near the bed overnight. A phone or tablet on the charger becomes a desk clock, and a Windows PC runs a small app that pairs once with a code.

- Desk clock mode: dim clock, next alarm, charging status, heartbeat every 30 seconds and a local timer
- Both kinds of device keep a copy of the next 24 hours and pull it again every 5 minutes
- PC pairing: the app shows a code, the signed-in browser confirms it, the app receives its device token once
- Windows app: full screen alarm window that cannot be closed, volume forced up, local challenge when offline
- Standby tab shows which devices are ready tonight

<img src="docs/readme/screens/08-phone-desk-clock.jpg" width="100%" alt="Phone in desk clock mode, the same phone ringing, and the good morning summary with the wake score.">

<sub>Phone in desk clock mode, the same phone ringing, and the good morning summary with the wake score.</sub>

<p><img src="docs/readme/screens/09-standby-devices.jpg" width="49%" alt="Standby tab with a paired PC and a phone, both ready tonight."> <img src="docs/readme/screens/10-pair-pc.jpg" width="49%" alt="Confirming the pairing code of a Windows PC in the browser."></p>

<sub>Left: Standby tab with a paired PC and a phone, both ready tonight. · Right: Confirming the pairing code of a Windows PC in the browser.</sub>

<p><img src="docs/readme/screens/11-windows-app.jpg" width="100%" alt="Windows app UI files: offline alarm window and the settings window with its checklist."></p>

<sub>Windows app UI files: offline alarm window and the settings window with its checklist.</sub>

### 5. Smart home

Smart lights are optional. The user connects a Tuya or Smart Life home with a three step wizard and a key from tuya.ai, then adds device rules to any alarm.

- The key is tested with Tuya before it is saved, encrypted, and never shown again
- Devices grouped by room with online status and a test button
- Rules per device: before the alarm with a gradual ramp, together with it, during snooze, or after waking
- Blink until awake, then restore the previous state, set a morning scene, or leave as is

<img src="docs/readme/screens/12-smart-home.jpg" width="100%" alt="Connected smart home with devices by room.">

<sub>Connected smart home with devices by room.</sub>

### 6. History and wake score

Every ring is recorded with its snoozes, the minutes it took to wake up, the messages sent and the devices that rang. A daily wake score and a streak make the habit visible.

- Score starts at 100, minus 10 per snooze and 1 per minute after the first two, at least 0
- Streak counts days where every alarm scored 70 or more
- 7 and 30 day charts with a table view
- CSV export
- Every screen is available in Indonesian and English

<img src="docs/readme/screens/13-history.jpg" width="100%" alt="History with streak, average minutes to wake and the 7 day wake score.">

<sub>History with streak, average minutes to wake and the 7 day wake score.</sub>

<p><img src="docs/readme/screens/18-english.jpg" width="100%" alt="The same History screen in English."></p>

<sub>The same History screen in English.</sub>

### 7. Agent and MCP

AgentBuff connects AntiKebo to the user's agent automatically after purchase. The Agent page shows example requests, recent activity from the web, the agent and devices, and manual tokens for other MCP clients.

- 48 tools for alarms, templates, voices, QR codes, channels, devices, smart home, history and settings
- Tools that create something accept a client reference, so a repeated call does not create a duplicate
- Deleting tools require confirm: true
- Turning off, snoozing or answering a ringing alarm is deliberately not a tool

<img src="docs/readme/screens/14-agent.jpg" width="100%" alt="Agent page with example requests and recent activity, including an alarm created over MCP.">

<sub>Agent page with example requests and recent activity, including an alarm created over MCP.</sub>

### 8. Settings and QR wake codes

Settings holds the account, permissions, nickname, time zone, language, bedtime, theme and the defaults for new alarms. QR wake codes are printed and placed far from the bed.

- Defaults for new alarms: character, voice, sound, challenge, snooze, channels, commitment and still awake check
- Bedtime reminder on or off
- QR wake code page ready to print; scanning it is the challenge
- Delete all data with a typed confirmation

<img src="docs/readme/screens/15-qr-wake-code.jpg" width="100%" alt="Printable QR wake code for the bathroom.">

<sub>Printable QR wake code for the bathroom.</sub>

<p><img src="docs/readme/screens/16-settings.jpg" width="100%" alt="Settings: account, AgentBuff permissions and personal preferences."></p>

<sub>Settings: account, AgentBuff permissions and personal preferences.</sub>

## How it is built

AntiKebo has four parts: a Next.js 16 server that serves pages, the REST API, a server-sent events stream and the MCP endpoint; a separate Node worker that runs the scheduler and every timed step; PostgreSQL 16; and a Windows app built with Tauri 2 and Rust. The user's AgentBuff account provides sign-in, the access check, chat channels, message sending and voice clips.

The server is the single source of truth. Every active alarm always has exactly one waiting event. The worker keeps the nearest event in memory with an exact timer plus a one second safety tick, hears changes through LISTEN/NOTIFY, and claims due events with FOR UPDATE SKIP LOCKED. Standby devices also hold a 24 hour copy of the schedule and ring on their own timer, so a late server event or a lost connection does not mean a missed alarm.

There is no AI inside AntiKebo. Scolding scripts, messages and challenges come from data in the repo. Voice clips are made by the user's own AgentBuff with the user's voice settings, stored once and reused until the text, voice or style changes. If a clip is missing, the device reads the same line with its built-in voice.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img src="docs/readme/architecture-light.svg" width="100%" alt="How AntiKebo is built."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/data-model-dark.svg"><img src="docs/readme/data-model-light.svg" width="100%" alt="Data model"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-1-dark.svg"><img src="docs/readme/flow-1-light.svg" width="100%" alt="Ringing an alarm on time"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-2-dark.svg"><img src="docs/readme/flow-2-light.svg" width="100%" alt="Stopping it"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-3-dark.svg"><img src="docs/readme/flow-3-light.svg" width="100%" alt="Pairing a Windows PC"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-4-dark.svg"><img src="docs/readme/flow-4-light.svg" width="100%" alt="Creating an alarm from chat"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-5-dark.svg"><img src="docs/readme/flow-5-light.svg" width="100%" alt="Ringing offline on a PC"></picture>

### Security

- 18 of the 24 tables, including alarms, events, challenges, devices, voice clips, smart home and MCP tokens, have row-level security enabled and forced; the web server and worker connect with roles that cannot bypass it.
- No route, MCP tool or internal key can stop, snooze or answer a ringing alarm; a build check fails if such a path appears.
- Challenge answers are stored as salted HMAC values and are never sent to the browser or written to logs.
- The Tuya key and push subscriptions are envelope encrypted; device tokens and MCP tokens are stored only as hashes.
- Content Security Policy with a nonce, rate limits on every route, and MCP limits per user across all of that user's tokens.
- The app refuses to start when a required variable is missing, and refuses the mock AgentBuff mode unless the origin is localhost.

### Decisions

| Decision | Why |
| --- | --- |
| No AI inside the app | Messages, scripts and challenges are plain data. Voice clips come from the user's own AgentBuff, so AntiKebo never holds a voice API key. |
| A Windows app, not only a web page | A browser tab can be closed. Only a program can keep the sound playing and bring the alarm window back. |
| Send messages directly | Asking an agent to write each message is slow, costs tokens and can be refused. AgentBuff sends the exact text in one to two seconds. |
| Server truth, device copy | The server decides when an alarm stops, but devices keep 24 hours of schedule so they ring even when the server event is late. |
| Challenges never dead-end | A wrong answer gives a new question, three wrong drop a level, and a camera failure falls back to hard arithmetic. |
| Web and chat parity by build check | Every web action needs an MCP tool or a written exception, so the agent never falls behind the web app. |
| State the limits | The product says plainly that a closed tab or a powered off PC cannot ring, and suggests a backup alarm for very important days. |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stack-dark.svg"><img src="docs/readme/stack-light.svg" width="100%" alt="AntiKebo stack."></picture>

### Highlights

- The worker claims due alarms with FOR UPDATE SKIP LOCKED and wakes on LISTEN/NOTIFY, so two workers never ring the same alarm and a restart resumes one that is ringing.
- Challenge answers are stored only as salted HMAC hashes, and a build check guards the single code path that may stop or snooze an alarm.
- The same golden example files test the challenge rules in the TypeScript server and in the Rust desktop app, so offline challenges on a PC match the server.
- 18 of the 24 tables, including alarms, events, challenges, devices, voice clips and tokens, have row-level security enabled and forced, and the app uses database roles that cannot bypass it.
- CI runs a mock AgentBuff and a mock Tuya server, so sign-in, chat messages, voice clips and light commands are tested without real accounts.

## Getting started

AntiKebo runs locally against mock servers for AgentBuff and Tuya, so no real account or key is
needed. Signing in with a real AgentBuff account only works for AgentBuff's own client, so outside
the AgentBuff team the mock sign-in is the way to run it.

### Requirements

- Node.js 22 or newer and pnpm 10 (the repo pins `pnpm@10.28.0` in `packageManager`)
- PostgreSQL 16 that you can reach with a superuser `psql` (a local install or a Docker container)
- bash and `openssl` for the setup script (on Windows, Git Bash works)
- Optional, for the Windows app only: a Rust toolchain (`cargo`)

### Run it locally

```bash
pnpm install --frozen-lockfile
bash scripts/siapkan-lokal.sh   # writes .env.local with random values, creates DB roles and the database, runs migrations
pnpm tiruan                     # mock AgentBuff (sign-in, access, channels, messages, voice) on :3199 and mock Tuya on :3198
pnpm dev                        # web app on http://localhost:3100
pnpm worker                     # worker: scheduler, messages, voice queue, smart light steps
```

Open http://localhost:3100, choose **Masuk dengan AgentBuff**, then pick one of the test accounts on
the mock sign-in page. The mock Tuya server accepts any key that starts with `sk-SG` followed by
letters or digits.

Notes the old README left out:

- `scripts/siapkan-lokal.sh` expects PostgreSQL on `127.0.0.1:5432` and a superuser `psql`. Set
  `PSQL_SUPER` to change the command, for example
  `PSQL_SUPER="docker exec -i my-postgres psql -U postgres"`. It never overwrites an existing
  `.env.local`.
- The app refuses to start when a required variable is missing (`src/lib/env.ts`), and refuses mock
  mode (`AGENTBUFF_TIRUAN=1`) unless `APP_ORIGIN` is localhost.
- `pnpm worker` runs the real scheduler now. Without it, alarms never ring.
- `pnpm build` runs the guard script (`scripts/jaga.mjs`) before `next build`.

### Checks

| Command | What it does |
| --- | --- |
| `pnpm jaga` | Guard: no path that silences an alarm, web and MCP parity, env example complete, no long dashes in product text |
| `pnpm tsc` | Type check |
| `pnpm lint` | ESLint |
| `pnpm format:cek` | Prettier check (`pnpm format` writes) |
| `pnpm test` | Vitest: unit, integration on PGlite, mock servers, and scheduler tests on PostgreSQL when available |
| `pnpm build` | Guard plus production build |
| `pnpm start` | Production server on port 3100 |
| `pnpm test:e2e` | Playwright; starts the mock servers and `pnpm dev` (or `pnpm start` with `E2E_PRODUKSI=1`) |
| `pnpm db:migrate` | Additive SQL migrations as the migration role |
| `cd pc && cargo test --workspace` | Rust logic and golden examples for the Windows app |

### Environment variables (names only)

Required for the web server: `DATABASE_URL`, `APP_ORIGIN`, `SESSION_SECRET` (at least 32
characters), `ENCRYPTION_KEK`, `AGENTBUFF_ISSUER`, `AGENTBUFF_ORIGIN`, `AGENTBUFF_PRODUCT_KEY`,
`AGENTBUFF_MASUK_CLIENT_ID`, `AGENTBUFF_MASUK_CLIENT_SECRET`, `VAPID_PUBLIC_KEY`,
`VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`.

Optional: `DATABASE_URL_MIGRASI`, `DATABASE_URL_WORKER`, `LOG_LEVEL`, `ANTIKEBO_HAK_LAJU_PER_DTK`,
`AGENTBUFF_TIRUAN`, `AGENTBUFF_TIRUAN_URL`, `TUYA_BASIS_UJI`, `OPERATOR_KABAR`, `UNDUH_DIR`.

Database role passwords used by Docker Compose and the setup script: `ANTIKEBO_SUPER_PASSWORD`,
`ANTIKEBO_MIGRASI_PASSWORD`, `ANTIKEBO_APP_PASSWORD`, `ANTIKEBO_WORKER_PASSWORD`.

See `.env.example` for comments on each one.

### Docker

`deploy/Dockerfile` builds one image for the web server, the worker and migrations.
`deploy/docker-compose.yml` runs PostgreSQL 16, the web server and the worker for a server
install: it publishes no ports, joins an external reverse proxy network, and reads its variables
from an env file passed with `docker compose --env-file`. `deploy/pasang-pertama.sh` prepares a
fresh server once, and `deploy/deploy.sh` deploys with a backup, row counts and a row-level
security test. For local development, use the steps above instead.

### Windows app

The Windows app lives in `pc/` (Tauri 2). Its pure logic and HTTP client are tested with
`cd pc && cargo test --workspace`; the installer is built on Windows by
`.github/workflows/pc.yml`.

### Project structure

```
src/app/            Routes: landing, sign-in, /app screens, /api, /mcp, PC pairing, downloads
src/components/     App screens, ringing screen, shared UI
src/lib/            Domain logic: recurrence, scheduler, challenges, voice, messages, Tuya,
                    MCP tools, AgentBuff client, Drizzle schema and SQL migrations, i18n (id, en)
src/worker/         Worker entry point
pc/                 Windows app: inti (pure Rust logic), klien (HTTP and SSE), src-tauri, ui
public/             PWA icons, service worker, the 8 synthesized alarm sounds
scripts/            Local setup, migrations, guard, sound and icon builders, PC release helper
tests/              unit, integrasi, pg, emas (golden examples), e2e, tiruan (mock servers)
deploy/             Dockerfile, docker-compose.yml, database roles, deploy and backup scripts, RLS test
docs/               Concept, PRD, architecture, design, integration, PC app, voice, MCP tools (Indonesian)
skill/              Companion skill file for the AgentBuff agent
integrasi-portal/   Marketplace listing drafts
.github/workflows/  ci.yml (web), pc.yml (Windows app)
```

### What was run for this write-up

On 26 Nov 2026, in a copy of the repo at commit `09fd9b6`: `pnpm install --frozen-lockfile`, a
PostgreSQL 16 container, `scripts/siapkan-lokal.sh` with `PSQL_SUPER` pointing at that container
and a hand-written `.env.local` on other ports, `pnpm tiruan`, `next dev`, then `next build` and
`next start`, and `pnpm worker`. Tests and the Rust build were not run on that machine.

### License

All rights reserved. See [LICENSE](LICENSE). AntiKebo is a paid product on the AgentBuff Marketplace; the code is shown here for reference.

## Related

- [Smart Home for AgentBuff](https://github.com/nugrahalabib/agentbuff-tuya-showcase)
- [AgentBuff](https://github.com/nugrahalabib/agentbuff-showcase)
- [Absentra](https://github.com/nugrahalabib/Agentbuff-Absentra)
- [All my work on GitHub](https://github.com/nugrahalabib)

---

<sub>Made by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib) · [nugrahalabib.com](https://nugrahalabib.com) · [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com)</sub>
