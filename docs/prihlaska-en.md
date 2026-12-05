# Grok for Builders application — draft answers (EN)

## (A) Who I am

I'm Ladislav, an IT guy with a background in measurement and control engineering. In my free time I'm a ham radio operator and a tinkerer — I like connecting things and pushing them to the point where they actually run. I am building a personal "bot office" powered by Grok that helps me with work and with running my household. It's not a company, it's my own project that I use every day.

## (B) What I build

I'm building an office of AI bots where Grok is the main assistant and coordinator. My assistant Klára (Grok Bot) talks to me in Czech, keeps context, hands out work to specialized bots and checks their results. Everything is visible on an office dashboard running on a Raspberry Pi, and the bots are connected to Home Assistant, so they also keep an eye on the house.

- **Klára (Grok)** — main assistant: talks to me, plans, assigns and reviews work.
- **Specialized bots** — Marek (work: calendar, tasks), Lucie (mail and Messenger: sorting, draft replies, alerts), Ondra (news: daily digests, source monitoring).
- **Programmer** — T3 Code on my Windows work PC (Claude and Codex). Klára gives it tasks in a fixed format GOAL / ALLOWED TO TOUCH / DONE MEANS; the programmer verifies the result on its own and writes down a lesson learned. The cheapest model that can handle the task is chosen, and usage limits are tracked.
- **Office dashboard** — a web page in plain SVG + CSS + JS with no libraries: an isometric office where the bot characters move around based on what they are doing (at the computer, at the wall calendar, at the lessons board). It runs in kiosk mode on a Raspberry Pi display; statuses arrive as simple push messages (bot, status, step).
- **Home Assistant** — bots read home states (electricity, boiler, presence, cameras), send notifications and report anomalies; the boiler alarm watches the temperature trend and speaks up before there is a problem. Voice alerts (TTS) play on a Raspberry Pi.
- **Small local models** (Qwen, Granite via llama.cpp) — for cheap, non-urgent work such as mail sorting.

What isn't perfect yet: it's a single-household setup, not a finished product; the dashboard only shows what the bots report themselves; I use local models only where a slower and less precise answer is fine. I don't have usage numbers compiled yet, so I'm not quoting any.

## (C) How I use Grok

- As the main assistant and orchestrator of the whole bot office.
- For everyday communication in Czech — questions, decisions, quick summaries.
- For planning and daily overviews (work, calendar, news).
- For reviewing the output of coding agents — Klára assigns a task and then checks whether what was asked for is really done.
- For writing texts.
- With tools: calendar, mail, web, files, shell.

## (D) Why I want in

**What I'd get from the program:**
- Higher limits and credits so I can run several bots at once without constantly rationing.
- Early access to new features so I can try them right away in a real multi-agent setup.
- Feedback from the team on the architecture and on how I use Grok as an orchestrator.

**What I'd give back:**
- Lessons from running multi-agent orchestration day to day — what works and what doesn't.
- Practices for saving limits: picking the cheapest model that can do the job and moving non-urgent work to local models.
- Safe hand-off of work to agents: a fixed task format (goal, what may be changed, when it's done), independent verification of the result and a written lesson after every task.
- A public repo describing the office architecture and the Home Assistant integration as an example for other builders.

## (E) Short version (~600 characters)

I'm Ladislav, an IT guy, ham radio operator and tinkerer with a measurement and control background. I'm building a personal office of AI bots: Grok as my main assistant Klára talks to me in Czech, coordinates specialized bots (work, mail, news), assigns tasks to coding agents and checks their results. The bots are connected to Home Assistant (electricity, boiler, cameras) and a Raspberry Pi dashboard shows their work. From the program I want higher limits and early access; I'll give back lessons on multi-agent orchestration and saving limits.
