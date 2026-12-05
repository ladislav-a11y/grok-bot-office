# grok-bot-office

_Osobní kancelář AI botů s Grokem v čele, napojená na Home Assistant._

A personal office of AI bots led by Grok, with a live isometric dashboard and Home Assistant integration.

## What it does

- **Klára** (Grok Bot) is the main assistant. She talks to the owner in Czech, keeps context, assigns work to other bots and checks the results.
- **Specialized bots** handle their own areas:
  - **Marek** — work: calendar, tasks.
  - **Lucie** — mail and Messenger: sorting, draft replies, alerts.
  - **Ondra** — news: daily digests, source monitoring.
  - **Vojta** — workshop: hardware and IoT (Raspberry Pi, Home Assistant, ESP32, ham radio).
  - **Bára** — money and classifieds: bank statements, subscriptions, second-hand listings.
- **Programmer agent** — T3 Code on a Windows PC (Claude and Codex) receives coding tasks from Klára in a fixed format, verifies its own result and records a lesson learned.
- **Office dashboard** — an isometric office in the browser where bot characters move according to what they are doing right now.
- **Home Assistant** — bots read home states, send notifications and report anomalies (for example a boiler temperature trend going wrong).

## Architecture

```
                    +---------------------------+
                    |          Owner            |
                    |     (chat in Czech)       |
                    +-------------+-------------+
                                  |
                                  v
                    +---------------------------+
                    |   Klara  (Grok Bot)       |
                    |   main assistant,         |
                    |   orchestrator, reviewer  |
                    +---+-------+-------+---+---+
                        |       |       |   |
          +-------------+       |       |   +-----------------+
          v                     v       v                     v
   +-------------+      +-----------+ +-----------+   +------------------+
   | Marek       |      | Lucie     | | Ondra     |   | Programmer       |
   | work,       |      | mail,     | | news,     |   | T3 Code          |
   | calendar,   |      | Messenger | | digests   |   | (Claude / Codex) |
   | tasks       |      |           | |           |   | GOAL / ALLOWED / |
   +------+------+      +-----+-----+ +-----+-----+   | DONE MEANS       |
          |                   |             |         +--------+---------+
          |                   |             |                  |
          +---------+---------+------+------+------------------+
                    |                |
                    v                v
   +-------------------------+   +-----------------------------+
   | Status push messages    |   | Home Assistant              |
   | (bot, status, step)     |   | electricity, boiler,        |
   +------------+------------+   | presence, cameras (ONVIF),  |
                |                | TTS alerts                  |
                v                +-----------------------------+
   +-------------------------+
   | Office dashboard        |        +--------------------------+
   | SVG + CSS + JS,         |        | Small local models       |
   | kiosk on Raspberry Pi   |        | (Qwen, Granite via       |
   +-------------------------+        |  llama.cpp) for cheap,   |
                                      |  non-urgent work         |
                                      +--------------------------+
```

How work flows:

1. The owner talks to Klára. Klára decides which bot (or the programmer agent) should handle the request.
2. Each bot reports progress as a small push message: `bot`, `status`, `step`.
3. The dashboard turns these messages into movement: a bot walks to its computer when working, to the wall calendar when planning, to the lessons board when it records something learned.
4. Coding tasks go to the programmer agent in a fixed format:
   - **GOAL** — what should be achieved,
   - **ALLOWED TO TOUCH** — the only places it may change,
   - **DONE MEANS** — checkable criteria.
   The agent verifies the result itself, then writes a short lesson learned. Klára reviews it.
5. Model choice follows cost: the cheapest model that can do the job; usage limits are tracked. Non-urgent bulk work (such as mail sorting) can go to small local models.

## Home Assistant integration

- **Electricity** — consumption and prices.
- **Boiler** — temperatures, an alarm when readings deviate from the expected trend, and calibration of the measurement.
- **Temperature sensors** — custom ESP32-based sensors reporting into Home Assistant; some temperatures are read directly from an IP camera that watches a physical gauge/display.
- **Presence** — who is at home.
- **Cameras** — PTZ control via ONVIF; also used to read some temperatures off a physical display.
- **Voice alerts** — text-to-speech on a Raspberry Pi.

Bots read states from Home Assistant, send notifications and report anomalies. The boiler alarm watches the trend instead of a single threshold, so it can warn before a real problem appears.

## Tech stack

- **Grok (xAI)** — main assistant and orchestrator.
- **Claude and Codex in T3 Code** — programmer agent on a Windows PC.
- **Small local models** — Qwen, Granite via llama.cpp.
- **ESP32** — custom temperature sensors reporting into Home Assistant.
- **IP cameras** — PTZ via ONVIF, and reading some temperatures directly off a physical display.
- **Home Assistant** — home states, automations, notifications.
- **Dashboard** — plain SVG + CSS + JavaScript, no libraries.
- **Raspberry Pi** — dashboard kiosk display and TTS voice alerts.

## Screenshots

![Office dashboard](screenshots/office-preview.png)

_The live isometric office dashboard: Klára and the specialized bots (Lucie, Marek, Ondra, Vojta, Bára) in one office, each character moving according to what it is doing right now._

- Office dashboard: see above.
- Home Assistant dashboard on Raspberry Pi:

![Home Assistant dashboard](screenshots/ha-dashboard.png)

_The Raspberry Pi kiosk dashboard: a month calendar, local weather and wind, name-days, today's plan and room temperatures. The outdoor-camera tile is blurred for privacy._

## Lessons learned

- **Give agents a fixed task format.** Goal, what they may touch and what "done" means. It cuts misunderstandings and makes results checkable.
- **Let the agent verify its own work, then review it anyway.** Self-checks catch most mistakes; an independent review catches the rest.
- **Write down a lesson after every task.** A short note on what worked and what didn't makes the next task faster.
- **Pick the cheapest model that can do the job.** Strong models for hard problems, small or local ones for routine sorting. Track usage limits.
- **Keep status messages tiny.** Three fields (bot, status, step) are enough to drive a live dashboard and keep it decoupled from the bots.
- **Watch trends, not just thresholds.** For home sensors, a deviation from the trend warns earlier than a fixed limit.
- **Keep the public repo about architecture only.** No personal data, credentials, addresses or local paths in docs or code.
- **Be honest about limits.** This is a single-household setup, not a product; the dashboard only shows what bots report.

## License

TBD
