# LIFTR

LIFTR is an iPhone app that helps people cut down and quit nicotine. You log cigarettes, vapes and
pouches in a few taps, watch a score and a streak grow, and look after **Tuk**, a tortoise companion
who gets healthier as your habit improves. When a craving hits, the app walks you through a minute of
breathing, plays voice notes from people who care about you, or lets you talk it through with an AI coach.

The app is built to be warm, never shaming. A slip nudges your score down a little and moves Tuk back at
most one stage. It never wipes out your progress.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Repo layout](#repo-layout)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Backend API](#backend-api)
- [How the score works](#how-the-score-works)
- [Tuk artwork](#tuk-artwork)
- [Deployment](#deployment)
- [Security](#security)
- [Contributing](#contributing)

## Features

| Tab | What it does |
|---|---|
| **Home** | Today at a glance: streak, Liftr score, and Tuk's current stage and mood. |
| **Log** | One-tap logging for cigarettes, vapes and pouches. Manual entry with craving level (0 to 10), mood and a note. "Or just say it": speak one sentence like "I smoked three cigarettes" and on-device speech recognition fills it in. |
| **Progress** | Score history, streaks and patterns: your toughest time of day, heaviest weekday and common triggers. |
| **Coach** | Text coach (open-weights model) and a **Voice** mode: a live check-in with an ElevenLabs agent that can log your day and read back your progress. |
| **Circle** | People cheering you on. Save the voice notes and photos they send, to play during craving help. |

Also:

- **Craving help**: one minute of guided breathing with Tuk, a voice note from your circle, or a quick talk with Tuk.
- **Reminders**: local notifications with quick answers. A breather just before your toughest time of day, and an optional daily "How are you feeling?".
- **Offline first**: every log saves on the phone (SwiftData). The backend adds cloud storage, trends across devices and the text coach, and the app keeps working without it. Failed syncs retry the next time you log or reopen the app.

## How it works

```
 iPhone app (SwiftUI + SwiftData)
   |-- logs, score, Tuk, craving help      -> stored on the phone
   |-- POST /logs, GET /stats, POST /coach -> Node backend (holds every API key)
   |-- voice check-in                      -> ElevenLabs agent (token from the backend)

 Node backend (Express)
   |-- Snowflake       check-ins, daily totals, stats math
   |-- DigitalOcean    serverless inference (open-weights Llama) for the text coach
   |-- ElevenLabs      hands out private conversation tokens
```

Design rule: **numbers come from code and Snowflake, words come from the model.** The coach is only
allowed to use the stats it is given (`USER_STATS` and `APP_PROGRESS`) and never invents figures. No
API key ever goes into the iOS app.

## Repo layout

```
LIFTR/                   iOS app (SwiftUI)
  App/                   Tab routing
  Backend/               Backend client and settings
  Design/                Theme, fonts, tab bar, score arc
  Models/                SwiftData models, check-in store, score and pattern logic
  Services/              Quick voice log, reminders, voice note playback
  Tuk/                   Tuk stage and view (animated rig in a web view)
  Views/                 Home, Log, Progress, Coach, Circle, Craving help, Reminders
  Voice/                 ElevenLabs check-in partner and its client tools
  Resources/             Fonts, Tuk animation (tuk.html)
backend/                 Node server (Express): Snowflake, coach, ElevenLabs token
snowflake/setup.sql      One-paste Snowflake setup: warehouse, database, tables, role, service user
docs/elevenlabs-agent.md How to create and tune the voice agent
Config/                  Example config files (copy, do not edit in place)
tools/                   render-tuk-stills.js, builds Tuk's still images and the app icon
```

## Requirements

- **iOS app**: Xcode with an iOS 17.0+ deployment target, Swift 5. Swift packages resolve on first build
  (ElevenLabs Swift SDK, with LiveKit as a dependency).
- **Backend**: Node.js 22 or newer.
- **Accounts** (only for the features that need them): Snowflake, DigitalOcean (Gradient serverless
  inference) and ElevenLabs.
- **Tuk stills** (optional): Playwright with Chromium.

## Getting started

### 1. Run the iOS app

```sh
open LIFTR.xcodeproj
```

Pick an iPhone simulator and press Run. With no configuration the app works fully offline: logging,
score, Tuk, craving help and reminders all run on the device.

### 2. Run the backend (optional)

1. **Snowflake.** In Snowsight, open a SQL worksheet, paste all of `snowflake/setup.sql`, select
   everything and run it. Copy the `token_secret` from the last result. It is shown once.
2. **DigitalOcean.** In the control panel, open serverless inference, then Model Access Keys, and create one.
3. **ElevenLabs.** Create an API key in your account settings and set up the agent with
   [`docs/elevenlabs-agent.md`](docs/elevenlabs-agent.md).
4. **Keys.** Copy the example file and fill it in with **your own** values:

   ```sh
   cd backend
   cp .env.example .env
   npm install
   npm run dev      # restarts when you edit a file
   npm test         # checks the stats math
   ```

Try it:

```sh
curl localhost:8080/health

curl -X POST localhost:8080/logs -H "Content-Type: application/json" -H "X-User-Id: demo-user-0001" \
  -d '{"dayKey":"2026-10-24","quantity":3,"cravingLevel":6,"mood":"stressed"}'

curl localhost:8080/stats -H "X-User-Id: demo-user-0001"
```

### 3. Connect the app to the backend

1. Start the backend with `npm run dev`.
2. In the simulator, open the **Coach** tab (Text) and save `http://localhost:8080`. Or copy
   `Config/Backend.example.plist` to `LIFTR/Backend.plist` (gitignored).
3. From then on every check-in, whether one-tap, manual or by voice, also syncs to Snowflake, with
   cigarettes, vapes and pouches as separate rows.

On a real iPhone, `localhost` means the phone itself. Use your Mac's Wi-Fi address (for example
`http://192.168.1.20:8080`) or the deployed URL.

### 4. Connect the voice agent (optional)

1. Copy `Config/ElevenLabs.example.plist` to `LIFTR/ElevenLabs.plist` (gitignored).
2. Set `AgentID` to your agent's ID (starts with `agent_`).
3. For a private agent, also set `ConversationTokenURL` to `https://<your-backend>/elevenlabs/token`.

Or skip the plist: open **Coach**, switch to **Voice**, and paste the agent ID into the setup card.

## Configuration

### Backend environment variables (`backend/.env`)

| Variable | Purpose |
|---|---|
| `SNOWFLAKE_ACCOUNT`, `SNOWFLAKE_USER`, `SNOWFLAKE_PAT` | Snowflake account identifier, service user and the token printed by `setup.sql`. |
| `SNOWFLAKE_ROLE`, `SNOWFLAKE_WAREHOUSE`, `SNOWFLAKE_DATABASE`, `SNOWFLAKE_SCHEMA` | Defaults: `LIFTR_APP_ROLE`, `LIFTR_WH`, `LIFTR`, `APP`. |
| `DO_MODEL_ACCESS_KEY` | DigitalOcean serverless inference key. |
| `DO_MODEL_ID` | Model for the text coach. Default `llama3.3-70b-instruct`. |
| `ELEVENLABS_API_KEY`, `ELEVENLABS_AGENT_ID` | Used to mint conversation tokens. |
| `APP_TOKEN` | Optional. If set, the app must send it as `X-App-Token`. |
| `PORT` | Default `8080`. |

### App config files (all gitignored, copy from `Config/`)

| File | Keys |
|---|---|
| `LIFTR/Backend.plist` | `BaseURL`, `AppToken` |
| `LIFTR/ElevenLabs.plist` | `AgentID`, `ConversationTokenURL` |

## Backend API

| Route | What it does |
|---|---|
| `GET /health` | Returns `{"ok":true}`. No headers needed. |
| `POST /logs` | Saves a day. Body: `dayKey` (`yyyy-MM-dd`), `quantity`, and optionally `productType` (cigarette, vape, pouch, cigar, gum, other), `unit`, `cravingLevel` (0 to 10), `mood`, `note`, `source` (`voice` or `manual`). The same day and product again overwrites it. |
| `GET /stats` | Last 60 days of daily totals plus a summary: 7 and 30 day averages, change against the prior 30 days, nicotine-free days, heaviest weekday, cravings and moods. |
| `POST /coach` | Body: `messages` (the chat so far) and optionally `appProgress`. Returns `{"reply": "..."}`. The coach replies in under 120 words. |
| `GET /elevenlabs/token` | Returns `{"token": "..."}` for the app's `ConversationTokenURL`. |

Data routes need an `X-User-Id` header: a random ID (8 to 64 letters, digits or dashes) that the app
creates once and keeps. If `APP_TOKEN` is set, every route but `/health` also needs `X-App-Token`.

### Data model (Snowflake)

`daily_logs` holds one row per user, day and product (`quantity`, `unit`, `craving_level`, `mood`,
`note`, `source`). The `daily_totals` view adds each day up. Logging the same day and product again
overwrites it, matching the app.

## How the score works

All of this lives in `LIFTR/Models/RecoveryProgress.swift`. Cigarettes, vapes and pouches all count.

- **Sober streak**: consecutive logged days with no nicotine, ending today. If today is not logged yet,
  it counts back from yesterday, so it does not reset in the morning. An unlogged day in the past breaks it.
- **Baseline**: your usual amount per day, the average of your first 7 logged days.
- **Liftr score (300 to 850)**: each logged day scores from 0 (the baseline or more) to 1 (none). The
  score is 70% the average over the last 3 months and 30% the average since day one. It needs 14 logged
  days for full credit, so one great first day does not jump to the top. Unlogged days do not count
  either way.
- **Tuk's stage** follows the score:

  | Stage | Score |
  |---|---|
  | Smoking | 300 to 449 |
  | Cutting down | 450 to 579 |
  | Recovering | 580 to 669 |
  | Healthy | 670 to 749 |
  | Thriving | 750 to 850 |

  A slip moves Tuk back one stage at most below the best stage reached, and never back to Smoking once
  Tuk has left it.

## Tuk artwork

Tuk is animated from `LIFTR/Resources/Tuk/tuk.html`. The app shows still images while the animation
loads, for small avatars, and when Reduce Motion is on. After changing `tuk.html`, regenerate them:

```sh
npm install --no-save playwright && npx playwright install chromium
node tools/render-tuk-stills.js
```

This writes the `Tuk1` to `Tuk5` and `TukHead1` to `TukHead5` image sets and the app icon into
`LIFTR/Assets.xcassets`.

## Deployment

The backend runs on DigitalOcean App Platform:

1. Create App, choose GitHub, pick this repo and set the **source directory** to `backend`.
2. It detects Node and runs `npm start`. Set the HTTP port to 8080.
3. Add every variable from `.env.example` as an environment variable and tick **Encrypt** for secrets.
4. Put `https://<your-app>.ondigitalocean.app/elevenlabs/token` into `ConversationTokenURL` and turn on
   authentication on the ElevenLabs agent.

For a release build, use a **private** ElevenLabs agent. A public agent lets anyone with the agent ID
talk to it on your credits.

## Security

- Never commit `.env`, `Backend.plist` or `ElevenLabs.plist`. They are gitignored.
- Never put an API key in the iOS app. Anything built into an app can be extracted, so `APP_TOKEN` only
  keeps out casual callers.
- `backend/.env.example` must contain **placeholders only**. Use your own keys in `backend/.env`.
- The coach is not a doctor. Its prompt tells people to contact a clinician, a quitline (1-800-QUIT-NOW
  in the US) or emergency services for medication questions, severe withdrawal, chest pain or thoughts
  of self-harm.

## Contributing

1. Branch from `main`, for example `git checkout -b my-change`.
2. Run `npm test` in `backend/` and build the app in Xcode before opening a pull request.
3. Keep copy warm and non-judgmental, and keep numbers coming from code, not from the model.

## Credits

Fonts: Figtree, Courier Prime and Patrick Hand, under the SIL Open Font License (see
`LIFTR/Resources/Fonts/OFL.txt`). Voice by [ElevenLabs](https://elevenlabs.io), realtime by
[LiveKit](https://livekit.io), data on [Snowflake](https://www.snowflake.com), coach inference on
[DigitalOcean](https://www.digitalocean.com).
