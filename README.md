# Claude Editing System for Premiere Pro

**Bottom line:** I built an extension that lets Claude edit inside my open Premiere Pro project from plain-language prompts. It removes silences, filler words, repeated takes and bad takes, and it builds motion graphics on request. Everything lands as a normal, editable timeline, so I keep full control.

## Links

| What | Where |
|---|---|
| My portfolio | https://pawankushwaha.com/portfolio/ |
| My website | https://pawankushwaha.com |
| Another build: my blog and portfolio site | [My-blog](https://github.com/Pawankkushwaha/My-blog) |
| Another build: Chrome extension | [Popular Recently for YouTube](https://github.com/Pawankkushwaha/Popular-Recently-for-YouTube) |
| Other projects | [YouTube Goal Tracker](https://github.com/Pawankkushwaha/yt-goal-trackerr), [Social Media Analytics Tracker](https://github.com/Pawankkushwaha/social-media-analytics-tracker), [Marketing Funnel Analysis](https://github.com/Pawankkushwaha/marketing-funnel-analysis-google-sheet) |

## What it looks like

**Claude Bridge panel inside Premiere Pro, connected and running jobs**

![Claude Bridge panel connected inside Premiere Pro](assets/premiere-panel.png)

**Claude working through an edit: reading the script, the sequence and the screen recording**

![Claude session running an edit](assets/claude-session.png)

## The problem

Editing was all manual, and it took a lot of time.

- I had to remove mistakes, silences, filler words and bad takes by hand.
- I had to add promotional graphics by hand. Designing them could take hours or days.
- Other tools did not fix this. I had to design in one place, export, and drag the result into the timeline.
- AI video tools took my raw video and gave back a finished one, with no control. The only way to change anything was to type more prompts, which was not effective.

I wanted a solution inside the tool I already edit in, Premiere Pro. So I built an extension with Claude Code.

## What it does

**Cuts**
- Reads the transcript from my Premiere project and checks it against my video script.
- Removes silences, filler words, repeated takes and bad takes, and keeps the best take.
- Shows a dry run first, then applies the cuts on a duplicate sequence. My original stays untouched.
- Leaves a cut in when it is unsure, and flags it for me to decide.
- Keeps silent stretches where the screen is active, so useful screen action is not cut as dead air.

**Visuals**
- Zooms and pans the screen recording to follow the cursor, after I lock the timeline.
- Builds motion graphics as separate layers on their own track, only when I ask. I can move, trim or ask for a rebuild.
- Uses markers to flag uncertain cuts, B-roll spots, fixes and notes, so I can review fast.

**Housekeeping**
- Imports footage and sorts it into the right bins.
- Changes clip properties in bulk and queues exports.
- Checks the finished video for privacy issues, loudness and quality before export.

**Learning**
- Compares Claude's cut with my final edit, to see what I changed and why.
- Records my editing habits as observations. Nothing becomes a rule until I approve it.

## How it works

```mermaid
flowchart LR
  A["Me, in plain language"] --> B["Claude"]
  B --> C["Local server<br>(MCP)"]
  C --> D["Claude Bridge panel<br>inside Premiere Pro"]
  D --> E["My timeline"]
```

- Claude calls tools: read the timeline, build sequences, add markers, change clip properties and queue exports.
- The server runs on my own computer, and the connection is protected with a secret token.
- The panel inside Premiere receives each instruction and carries it out in my open project.
- Premiere's own Undo still works, so I can always step back.

## It follows my system

- **My editing SOP:** it works from the written editing rules I keep in Notion, so every edit follows the same steps.
- **My references:** it learns my style from reference videos and notes I keep in local files and Notion pages, and it measures them the same way every time.
- **My approval:** the AI proposes a change with evidence, and I decide. Only then does the SOP or a rule change.
- **My review gate:** Claude does the rough cut, I review and lock the timeline, and graphics come only after that.

## Results

- It works on my real footage inside Premiere Pro, and I use it to rough-cut my videos.
- On my first real Short, I kept every cut that Claude made automatically.
- I stay in control of the timeline, which no other AI editor I tried gave me.
- I do not have time-saved numbers yet, so I am not claiming any. I will add them once I have logged enough edits.

## Limits and what I learned

- **Template text:** Claude can place a graphics template on the timeline, but it cannot type text into it. I type that in Premiere.
- **Saved effect presets:** it can use Premiere's built-in effects, but not the presets I saved myself.
- **Adobe's documentation conflicts with itself on time units.** So the script tests its own writes and reads every result back.
- **Deleting a clip and closing the gap did not work through the bridge.** Rebuilding the cut from a list of ranges on a duplicate sequence did.
- **Extension platform:** it is built on Adobe's older CEP panel system. It works on current Premiere, and the server can move to Adobe's newer system later.

## Built with

| Layer | Tool |
|---|---|
| AI builder and editor | Claude Code, Claude |
| Connection to Claude | Model Context Protocol (MCP), TypeScript, Node.js |
| Inside Premiere | Adobe CEP panel and ExtendScript |
| Media analysis | ffmpeg |
| Motion graphics | Rendered in a headless browser, composed with ffmpeg |
| Editor | Adobe Premiere Pro |
| My rules | Editing SOP and notes in Notion, instruction files in local folders |
| Testing | A test harness with a mock Premiere, 15 automated tests passing |

## What building this involved

- **Starting from my own pain.** I used the manual editing process first, then built the fix.
- **Building a bridge to a closed tool.** Premiere has no simple API, so I built a panel and a local server that talk to each other.
- **Testing without Premiere open.** A mock Premiere checks the code before it touches a real project.
- **Fixing real problems on real footage.** Each failure on a real edit led to a code fix or a written rule.
- **Keeping the human in charge.** Dry runs, duplicate sequences, uncertain cuts left in, and my approval before anything graphic or any rule changes.
- **Turning my habits into a system.** My SOP, references and edit comparisons feed back into how Claude edits.

## About me

I am Pawan Kushwaha, a final-year B.Tech student at NIT Allahabad and a content creator with 54K+ YouTube subscribers. I build tools and systems with AI, and I share what I learn in public.

## About this repo

This repository is a project showcase, not the source code. It exists to document what the system does without publishing the code or my private editing files.
