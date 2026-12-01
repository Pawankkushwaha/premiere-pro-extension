# Claude Editing System for Premiere Pro

**Bottom line:** I built an extension that lets Claude edit inside my open Premiere Pro project from plain-language prompts. It removes silences, filler words, repeated takes and bad takes. It builds motion graphics and picks face-aware effects beat by beat. It turns a long-form edit into vertical Shorts. Everything lands as a normal, editable timeline, so I keep full control.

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
- Builds the cut on a new sequence in one run. My original stays untouched.
- Places each cut point from the audio itself, so word endings are not clipped and no dead air is left at the start of a piece. When unsure, it leaves the audio in.
- Leaves a cut in when it is unsure, and flags it with a marker for me to decide.
- Mutes audible breaths on their own clip.
- Spots a second take of the same explanation, even when it sits far from the first, and keeps the better one.
- Restores every setting I had already applied (masks, audio levels, effects, crops) when it rebuilds a sequence, and reads each one back to check.

**Visuals**
- Zooms and pans the screen recording to follow the cursor, after I lock the timeline. Zooms ease in and out, stay inside the platform safe zone and never cut my face in half.
- Builds motion graphics, text styles, floating cards and call-to-action clips in Remotion, as separate layers on their own track, only when I ask. I can move, trim or ask for a rebuild.
- Uses a pack of 51 face-aware effects on my talking-head footage. They track my face and cut me out of the background, so text and cards can sit behind my head. Claude picks the effect for each beat, and switches between a full-frame face, a face bubble over the screen, and no face at all.
- Plans B-roll from real frames of the timeline, with a precise range for every spot, and places screen-recording B-roll as video only, with full trim handles.
- Uses markers to flag uncertain cuts, B-roll spots, fixes and notes, so I can review fast.

**Repurposing**
- Reframes a finished long-form edit into a vertical 9:16 Short. I set the first clip by hand, then Claude applies the same face and screen framing to every other clip.
- Moves the screen position clip by clip to follow the cursor, and switches between layouts such as full face, a 55:45 split, and a screen card with my face in a circle.
- Ends every Short with the same call-to-action graphic.

**Housekeeping**
- Imports footage and sorts it into the right bins.
- Changes clip properties in bulk, copies effects between clips and applies my own saved effect presets.
- Keeps the sequence list short by moving older versions into an archive bin.

**Shipping**
- Queues a background export, then checks the file against the platform spec.
- A separate publisher server uploads the finished video to my own YouTube channel. It does a dry run first, uploads as private by default, and only uploads for real after I approve the exact title and description.

**Learning**
- Compares Claude's cut with my final edit, to see what I changed and why.
- Records my editing habits as observations. Nothing becomes a rule until I approve it.

## What improved since the first version

Every change below came from a real edit where I corrected Claude, and each one went through my approval before it became a rule.

- **Cuts are more accurate.** On three real edits, 98.7%, 98.9% and 99.1% of Claude's cuts survived in my final version. After I added audio-based cut points and re-tested against my final edit of one video, word endings cut too short fell from 25 of 44 to 2 of 38.
- **Rebuilds keep my settings.** A snapshot tool saves every clip setting before a rebuild, restores it and compares the two. A missing mask or audio level now counts as a failure, not a note. It exists because Claude lost these settings on four earlier rebuilds.
- **Zooms look better.** They ease in and out, pan between beats instead of zooming out and back in, stay centred in the safe zone, and check my face bubble first, so my face is shown fully or hidden fully.
- **Planning starts from real frames.** A frame-check tool rebuilds what the timeline looks like at a given second, so B-roll and graphics are planned and previewed against the actual picture. It came after I rejected 9 of 15 early B-roll proposals.
- **I review by markers.** I leave change requests as markers in Premiere, and Claude reads them all, applies them in one go and reports back on each one. A six-colour marker system keeps blockers, additions, audio notes and chapters apart.
- **A learning loop.** Edit comparisons and a pattern register feed back into the rules. A pattern becomes a rule only after repeat sightings and my approval.

## Usage insights

Every tool call is logged on my own computer. The log records the time, the tool, how long it took, and whether it worked. It never records arguments, results, file paths or tokens.

The panel inside Premiere reads that log:

- **Overview tab:** connection status, plus a Today block with the current video, calls, active time and exports.
- **Insights tab:** loaded only when I open it. It shows active time and calls for the last 7 days against the 7 days before, a day streak with a 15-week activity grid, what Claude did by type of work, progress per video (rough cut, enhance, export, upload), token use and failures.

Working time counts Claude's calls only, not my own hand-editing in Premiere.

**Overview tab, with the live job log**

![Overview tab showing the connection and the latest jobs](assets/panel-overview.png)

**Insights tab, docked next to my timeline in Premiere**

![Insights tab open inside Premiere Pro](assets/panel-insights-in-premiere.png)

**Insights tab, scrolled down: what Claude did, progress per video, tokens and health**

![Insights tab showing work breakdown, video progress, tokens and health](assets/panel-insights-detail.png)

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
- Several Claude sessions can share one Premiere connection, and a session can refuse to run if a different project is open.
- Premiere's own Undo still works, so I can always step back.

## It follows my system

- **My editing SOP:** it works from the written editing rules I keep in Notion, so every edit follows the same steps.
- **My references:** it learns my style from reference videos and notes I keep in local files and Notion pages, and it measures them the same way every time.
- **My approval:** the AI proposes a change with evidence, and I decide. Only then does the SOP or a rule change.
- **My review gate:** Claude does the rough cut, I review and lock the timeline, and graphics come only after that.

## Results

- It works on my real footage inside Premiere Pro, and I use it to rough-cut my videos.
- On my first real Short, I kept every cut that Claude made automatically.
- On three later edits, 98.7% to 99.1% of Claude's cuts stayed in my final version.
- I stay in control of the timeline, which no other AI editor I tried gave me.
- I do not have time-saved numbers yet, so I am not claiming any. I will add them once I have logged enough edits.

## Coming next

- **Claude chooses the clips for Shorts.** Today I pick which part of a long-form video becomes a Short, and Claude reframes and edits it. Next, I want Claude to read a finished long-form video and choose the clips to cut automatically. This is planned and not built yet.

## Limits and what I learned

- **Text in Premiere templates:** Claude can place a graphics template on the timeline, but it cannot type text into it. So I render text styles in Remotion instead, which works for any wording and timing.
- **Saved effect presets:** the built-in scripting cannot apply a saved preset by name. The extension reads the preset file and rebuilds each effect and value, and it matched my own masked clip on all 42 values it compared in a live test.
- **Clip speed and audio gain:** Premiere's scripting does not set these reliably. I set speed by hand, and Claude works with the audio level instead of the gain value.
- **Adobe's documentation conflicts with itself on time units.** So the script tests its own writes and reads every result back.
- **Deleting a clip and closing the gap did not work through the bridge.** Rebuilding the cut from a list of ranges on a new sequence did.
- **Extension platform:** it is built on Adobe's older CEP panel system. It works on current Premiere, and the server can move to Adobe's newer system later.

## Built with

| Layer | Tool |
|---|---|
| AI builder and editor | Claude Code, Claude |
| Connection to Claude | Model Context Protocol (MCP), TypeScript, Node.js |
| Inside Premiere | Adobe CEP panel and ExtendScript |
| Media analysis | ffmpeg |
| Motion graphics and text styles | Remotion (React), rendered as transparent video |
| Face-aware effects | Python, a pack of 51 effects |
| Editor | Adobe Premiere Pro |
| My rules | Editing SOP and notes in Notion, instruction files in local folders |
| Testing | A test harness with a mock Premiere, 44 automated tests passing |

## What building this involved

- **Starting from my own pain.** I used the manual editing process first, then built the fix.
- **Building a bridge to a closed tool.** Premiere has no simple API, so I built a panel and a local server that talk to each other.
- **Testing without Premiere open.** A mock Premiere checks the code before it touches a real project.
- **Fixing real problems on real footage.** Each failure on a real edit led to a code fix or a written rule.
- **Keeping the human in charge.** Duplicate sequences, uncertain cuts left in, and my approval before anything graphic or any rule changes.
- **Turning my habits into a system.** My SOP, references and edit comparisons feed back into how Claude edits.

## About me

I am Pawan Kushwaha, a final-year B.Tech student at NIT Allahabad and a content creator with 54K+ YouTube subscribers. I build tools and systems with AI, and I share what I learn in public.

## About this repo

This repository is a project showcase, not the source code. It exists to document what the system does without publishing the code or my private editing files.
