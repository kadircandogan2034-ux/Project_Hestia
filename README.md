<div align="center">

<img src="docs/banner.webp" alt="Hess: gets real work done on your PC, and asks before anything critical" width="100%">

**English** · [Türkçe](README.tr.md)

[Asterion](#asterion-the-ai-team) · [What it does](#what-it-does) · [Safety](#safety) · [Phone](#phone) · [Workshop](#electronics-workshop) · [How it works](#how-it-works) · [Tech](#tech)

</div>

Hess is a personal assistant for Windows that I have been designing and building for my own daily use since June 2026. You type, say "Hess", or write from your phone. It picks from 171 tools (files, shell, git, documents, browser, Windows apps, calendar, hardware) and does the job. Anything critical waits for your approval.

> [!NOTE]
> This is a showcase. Hess is a private project and its source code is not published. The app itself speaks Turkish. The screens and the film come from the real interface, translated into English for this page and filled with made-up data.

<a href="https://kadircandogan2034-ux.github.io/Project_Hestia/"><img src="docs/video-thumb.jpg" alt="Watch the one-minute film about Hess" width="100%"></a>

<sub>Watch the film. One minute, with sound.</sub>

<p align="center"><img src="docs/en/chat.webp" alt="Hess researching a topic: it writes a plan, works through it and reports back" width="78%"></p>

<sub>Ask for research and Hess writes a plan, ticks it off as it works, and reports with sources.</sub>

## Asterion, the AI team

Hess has a second screen for bigger jobs. Connect the AIs you already use, and each one becomes a member with its own name and shape, floating in the real Milky Way. The first one you connect is the leader.

<img src="docs/en/asterion.webp" alt="Three team members working on a project, with light running along the links between them" width="100%">

<sub>Light runs along a link when two members talk. You can drag them anywhere.</sub>

**Agree on "done" first.** Pick a project folder and describe the job. The leader reads the code, then shows you a short list of what has to be true at the end. You edit it, approve it, and only then does the work start.

<img src="docs/en/screens/team-criteria.webp" alt="The leader's list of done criteria, waiting for approval" width="100%">

**Work in parallel.** The leader splits the job on a shared board. Each member works in its own copy, takes the next open piece when it is free, and the copies are merged at the end. Risky pieces are read by another member.

<img src="docs/en/screens/team-board.webp" alt="Task board with finished, running and waiting pieces" width="100%">

**Check, then hand over.** A member who didn't write the code tries every item on your list. You get the result, the changed files, and buttons to send it to GitHub as a pull request or to undo the whole job.

<img src="docs/en/screens/team-result.webp" alt="Finished job: four criteria passed, four files changed" width="100%">

- Members can be Claude, ChatGPT, Gemini, Grok, DeepSeek, any OpenAI-compatible service, or a local Ollama model. Today Claude and ChatGPT members can work in a project; the others join the conversation.
- Commands are asked one by one, or you turn on automatic mode. Publishing, installing, deleting your existing files and reaching outside the folder are always asked.
- If a usage limit cuts a job short, it continues from where it stopped.

## What it does

<img src="docs/en/forms.webp" alt="The four forms of Hess: Great Sage, Raphael, Ciel and Dark Seraph" width="100%">

<sub>The orb evolves as you use Hess. Dark Seraph is a separate line, and it feeds on Hess's own mistakes.</sub>

| | |
|---|---|
| **Files and code** | Reads PDF, Word, Excel and images, searches projects, edits with a colored diff and undo, runs tests, commits |
| **Documents** | Word, Excel and PDF, including proper math; converts between formats and checks the output |
| **Computer care** | Disk cleanup, suspicious processes, startup programs, Defender; warns you once when something is wrong |
| **Calendar and reminders** | Day, week and month views with drag and drop, morning briefing, scheduled tasks |
| **Voice** | Wakes up to "Hess" on the local GPU, dictates into any program, speaks with its own locally generated voice |
| **Quick bar** | `Ctrl+Alt+H` asks a question from anywhere, without opening the window |
| **Health and study** | Calories, macros, water and sport; handwritten notes to PDF |
| **Modules** | A small store inside the app. Switch off what you don't need and its tools disappear from the model too |

<table>
<tr>
<td width="50%"><img src="docs/en/screens/calendar.webp" alt="Week view of the calendar"></td>
<td width="50%"><img src="docs/en/screens/maintenance.webp" alt="Computer maintenance panel next to the orb"></td>
</tr>
<tr>
<td align="center"><sub>Drag an event to move it, pull its edge to change its length</sub></td>
<td align="center"><sub>Windows open out of the orb, each on its own link</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/en/screens/health.webp" alt="Health page with calories, macros and water"></td>
<td width="50%"><img src="docs/en/screens/evolution.webp" alt="Evolution page with forms and daily seals"></td>
</tr>
<tr>
<td align="center"><sub>Calories, macros and water for the day</sub></td>
<td align="center"><sub>Forms, daily seals and achievements</sub></td>
</tr>
</table>

## Safety

The rule is simple: nothing critical happens without a yes, and no answer means no.

<p align="center"><img src="docs/en/screens/approval.webp" alt="Approval card: Hess wants to move a file to the recycle bin" width="78%"></p>

- **Approval cards** say in plain words what is about to happen, with a preview. They also arrive on the phone.
- **Outside text is data.** Instructions hidden in web pages, files, mail or the screen are not followed, and secrets are masked before a model sees them.
- **Protected places** such as Windows, SSH keys and Hess's own code can't be written, even with approval.
- **Emergency stop** (`Ctrl+Alt+F12`) cuts everything and locks Hess to chat only.
- **Plan mode** reads first and shows a numbered plan before changing anything.

## Phone

<img src="docs/en/phone.webp" alt="Live screen, approval card and calendar on the phone" width="100%">

The phone app works over home Wi-Fi or Tailscale. It shows the PC's screen live as H.264 video and lets you control it by touch, answers approval cards, and carries the same calendar. The PC can be woken from the phone through a small ESP8266 board. Nothing is open to the public internet.

## Electronics workshop

<img src="docs/en/screens/workshop.webp" alt="Electronics workshop with a 3D board and design findings" width="100%">

Hess reads KiCad and Proteus projects, compares the parts list with what is in the drawer, and reviews the design in plain Turkish: reversed capacitors, missing decoupling, floating gates, tracks too thin for their current. It simulates with ngspice, prepares the JLCPCB production package, and can sit next to KiCad and re-check the board on every save.

## How it works

```mermaid
flowchart LR
    U([You]) -->|text, voice, phone| UI[Desktop · quick bar<br/>phone app]
    UI --> B{{Brain<br/>Claude · local model}}
    UI --> A{{Asterion<br/>AI team}}
    B -->|tool calls| G{Guard<br/>approval · leak filter<br/>protected places}
    A -->|commands| G
    G -->|approval card| U
    G -->|allowed| W[Files · apps · browser<br/>git · hardware]
    S[Watchers<br/>reminders · health checks<br/>design checks] -->|notifications| UI
```

Short, frequent commands run without touching a model at all. Other requests start on a fast Claude model and move to a stronger one only when the work is hard. The **Local** button keeps a message entirely on the computer.

## Privacy

Personal data stays on the computer, and keys live in the Windows Credential Manager. When Claude is used, Hess asks before it reads files, mail, the screen or the clipboard. Wake word audio never leaves the PC, and the headset's microphone is released when the headset is off. External services are off by default.

## By the numbers

| Tools | Automated checks | Python | Front end | Commits |
|:---:|:---:|:---:|:---:|:---:|
| **171** | **2,600+** | **~68k** lines, 17k of them tests | **~20k** lines | **410+** since June 2026 |

## Tech

Python 3.12 · pywebview and WebView2 · plain JavaScript, WebGL and Canvas · Claude API · Ollama · faster-whisper · XTTS-v2 · SQLite · Playwright · FFmpeg · KiCad · ngspice · Arduino and ESP8266 · Tailscale

## License

All rights reserved. This repository holds text and images only; see [LICENSE](LICENSE). For a demo or details, reach me on LinkedIn.
