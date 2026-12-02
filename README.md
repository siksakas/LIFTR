# LIFTR

**Quit nicotine with a little tortoise on your side.**

LIFTR is an iPhone app for people cutting down or quitting cigarettes, vapes and nicotine pouches.
You log in one tap, watch your **LIFTR Score** climb, and look after **Tuk**, a tortoise who gets
healthier as your habit does. When a craving hits, Tuk breathes with you, plays voice notes from the
people who love you, or talks it through by voice.

LIFTR is built to be warm and never shaming. A slip only nudges your score down a little and moves Tuk
back at most one stage. It never erases your progress.

## Meet Tuk

Tuk mirrors your habit. As your score grows, Tuk moves through five stages:

| Stage | Name | LIFTR Score |
|---|---|---|
| 1 | Smoking | 300 to 449 |
| 2 | Cutting down | 450 to 579 |
| 3 | Recovering | 580 to 669 |
| 4 | Healthy | 670 to 749 |
| 5 | Thriving | 750 to 850 |

Tuk also has a mood and a day count ("Day 12 with Tuk"), and shows up everywhere in the app: on Home,
in craving help, in Coach, in reminders and as the app icon.

## The app

### Home
Tuk's little world, with a line from Tuk, today's count (with vapes and pouches shown beside it) and your
**LIFTR Score** out of 850, plus your change this week ("+18 this week", or "Starting point" in the first
week). The bell opens Tuk's reminders.

### Log
**One tap. No judgment.** Tap Cigarette, Vape or Pouch to log it, then optionally tag what set it off:
*Stress, Coffee, After a meal, Friends, Bored* or *Other*. You can undo the last log.

**Or just say it.** Tap the mic and say one sentence like "I smoked three cigarettes". Speech
recognition runs on the device.

Forgot yesterday? **Manual log** sets a whole day's count at once for today or yesterday, with a craving
level from 0 to 10, a mood and a note.

### Progress
- **The LIFTR Score** on a half-circle gauge banded by Tuk's five stages, with the points left to the next stage.
- **How it's built:** 70% your last 3 months, 30% since day one.
- **Your score, week by week.**
- **When cravings hit:** bars for each part of the day, with the most common trigger for each. Tuk
  uses this to spot your toughest window.
- **Tuk's path** through the five stages.

### Coach
**Coach Tuk** is a live, spoken check-in. Tell Tuk how your day went and Tuk can log it for you and read
back your streak and score. Tuk only uses your own logs and never makes up numbers.

- Tuk opens with what stands out in your week, for example your **toughest window** ("Afternoons are
  usually tough"), and offers to plan a **breather** five minutes before it.
- After a call ends, the transcript joins your conversation and a card shows where today stands.
- Text chat is built in and is switched off for now, so Coach is voice only.

### Craving help
Open it any time an urge hits:

1. **Breathe with Tuk.** One minute of guided breathing: in, hold, out.
2. **Play a voice note** from your Circle.
3. **Talk with Tuk** by voice.

Using craving help is recorded, so Tuk can learn when cravings come.

### Circle
The people cheering you on. Invite them, and save the **voice notes and photos** they send. They play
during craving help, right when you need them.

### Reminders
Gentle nudges from Tuk, as local notifications you can answer without opening the app:
- A **breather** just before your toughest time of day.
- An optional daily **"How are you feeling?"**.

## How your score works

Cigarettes, vapes and pouches all count.

- **Sober streak:** consecutive logged days with no nicotine, ending today. If today is not logged yet,
  it counts back from yesterday, so it does not reset in the morning. A missed, unlogged day breaks it.
- **Baseline:** your usual amount per day, the average of your first 7 logged days.
- **LIFTR Score (300 to 850):** each logged day scores from 0 (your baseline or more) to 1 (none).
  Going from 6 a day to 3 scores 0.5. The score is 70% the average of the last 3 months and 30% the
  average since day one.
- **Fair start:** it needs 14 logged days for full credit, so one good first day does not jump to the top.
- **Gentle slips:** unlogged days count neither way, one slip is one day among many, and Tuk moves back
  one stage at most, and never back to Smoking once Tuk has left it.

The rules live in one place: `LIFTR/Models/RecoveryProgress.swift`.

## Privacy

Your logs are saved on your phone and the app works fully offline. If a backend is connected, check-ins
also sync to the cloud so trends follow you across devices. Voice notes and photos from your Circle stay
on the device. Speech for "Or just say it" is recognized on the device.

LIFTR is a support tool, not a medical one. For medication, nicotine replacement, severe withdrawal,
chest pain or thoughts of self-harm, contact a clinician, a quitline (1-800-QUIT-NOW in the US) or
emergency services.

## Run it

You need Xcode with an iOS 17 or newer simulator or iPhone.

```sh
git clone https://github.com/jackykijwattanapong/LIFTR.git
cd LIFTR
open LIFTR.xcodeproj
```

Choose an iPhone, press **Run**. Swift packages download on the first build. With no setup, everything
except the voice coach and cloud sync works.

### Turn on the voice coach (optional)
1. Create an ElevenLabs agent with [`docs/elevenlabs-agent.md`](docs/elevenlabs-agent.md).
2. Copy `Config/ElevenLabs.example.plist` to `LIFTR/ElevenLabs.plist` and set `AgentID`.
   Or open **Coach**, switch to **Voice**, and paste the agent ID into the setup card.

### Turn on cloud sync (optional)
Run the Node server in [`backend/`](backend/README.md) and save its address in the Coach tab, or copy
`Config/Backend.example.plist` to `LIFTR/Backend.plist`. Both plist files are gitignored.

## Under the hood

| | |
|---|---|
| **UI** | SwiftUI, Figtree, Courier Prime and Patrick Hand fonts |
| **Storage** | SwiftData, on the device |
| **Voice** | ElevenLabs conversational agent (LiveKit) with two tools the agent calls in the app: `log_daily_checkin` and `get_progress` |
| **Tuk** | Animated character in `LIFTR/Resources/Tuk/tuk.html`, with still images for small sizes and Reduce Motion |
| **Backend (optional)** | Node and Express, Snowflake for storage, an open-weights model on DigitalOcean for text coach, ElevenLabs tokens |

```
LIFTR/
  App/         tab routing           Models/    SwiftData models, score and patterns
  Views/       Home, Log, Progress,  Services/  voice log, reminders, voice notes
               Coach, Circle,        Voice/     ElevenLabs check-in partner and tools
               Craving help          Tuk/       Tuk stages and view
  Design/      theme, fonts, tab bar, score arc
backend/       optional Node server
snowflake/     optional database setup
docs/          voice agent setup
tools/         renders Tuk's still images and the app icon
```

After editing `tuk.html`, regenerate the stills with
`npm install --no-save playwright && npx playwright install chromium && node tools/render-tuk-stills.js`.

## Credits

Fonts: Figtree, Courier Prime and Patrick Hand, under the SIL Open Font License
(`LIFTR/Resources/Fonts/OFL.txt`). Voice by [ElevenLabs](https://elevenlabs.io).
