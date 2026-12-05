<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/hero-dark.webp">
  <img src="docs/brand/hero-light.webp" alt="Kangaroo — one AI for your phone, your servers and your computers" width="100%">
</picture>
</p>

<p align="center">
  <a href="#kangaroo-ai"><b>Kangaroo AI</b></a> &nbsp;·&nbsp;
  <a href="#kangaroo-desktop"><b>Desktop</b></a> &nbsp;·&nbsp;
  <a href="#voice-and-everyday-life"><b>Voice</b></a> &nbsp;·&nbsp;
  <a href="#grok-built-in"><b>Grok</b></a> &nbsp;·&nbsp;
  <a href="#security"><b>Security</b></a> &nbsp;·&nbsp;
  <a href="README.fr.md">Français</a>
</p>

<br>

Kangaroo is an **autonomous, multi-device AI system**. The same agent engine runs on the phone, on the computer and on
your servers — with the same memory, the same rules and the same approvals. It started as an SSH client for Android and
grew into a full agent harness: it reads, diagnoses, fixes, codes and automates. Anything risky waits for your approval,
every change can be undone, and secrets never reach a model.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/stats-dark.webp">
  <img src="docs/brand/stats-light.webp" alt="Scale: 480k lines of code, 235 screens, 508 test files, 518 builds, one developer" width="100%">
</picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/pillars-dark.webp">
  <img src="docs/brand/pillars-light.webp" alt="On the phone, on your servers, on the computer" width="100%">
</picture>
</p>

<br>

## Kangaroo AI

**One request, start to finish.** *“The shop site returns a 502 since this morning, can you look at prod?”* — Kangaroo AI
checks the server, reads the logs, finds the cause (disk full), proposes the fix, takes a snapshot, applies it after your
approval, checks that the site answers, and sums up before / after. Every card shows the exact command, the server and
the duration.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/phones-1-dark.webp">
  <img src="docs/brand/phones-1-light.webp" alt="On the phone: the agent at work, Tools, Mail, Voice" width="100%">
</picture>
</p>

- **A tool-using agent in the spirit of Claude Code** — commands on real servers, files, web search, parallel sub-agents,
  durable workflows that resume after a cut, goal mode, a tracked plan, automatic compaction, 40+ slash commands.
- **Plan · Ask · Auto** — in Auto, only what is truly critical is asked; destructive actions are confirmed by sliding.
- **Undo everything** — a snapshot on the server before every change, and a versioned history of every file touched.
- **Extensible** — MCP (40+ servers, OAuth, code mode), Claude-Code-compatible hooks and skills, memory, Spaces with
  their own sources (Drive, OneDrive, Dropbox, Nextcloud, servers).
- **Any model, subscriptions first** — SuperGrok, ChatGPT, API keys (xAI, Anthropic, OpenAI, Gemini, Mistral, Groq,
  OpenRouter), OpenAI-compatible providers and local models.

### Several AIs, side by side

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/frame-arena-dark.webp">
  <img src="docs/brand/frame-arena-light.webp" alt="Arena: GPT, Claude and Grok answer the same question; a judge compares" width="100%">
</picture>
</p>

The **Arena** asks several models the same question, lets them debate, and a judge from another account compares.
In code mode, each AI works in its own git worktree — the tests decide.

### Teams of agents

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/frame-mission-dark.webp">
  <img src="docs/brand/frame-mission-light.webp" alt="A live mission: lead, reader, analyst and guard" width="100%">
</picture>
</p>

**Missions** turn one sentence into a team — lead, readers, analysts, actors and a guard — with its tools, servers and
budget. Triggered by a schedule, a signed webhook, a server metric, a new file, an email or another mission. On the phone
or on the server agent, 24/7.

<br>

## Kangaroo Desktop

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/frame-desktop-dark-dark.webp">
  <img src="docs/brand/frame-desktop-dark-light.webp" alt="Kangaroo Desktop, dark theme" width="100%">
</picture>
</p>

- **Linked to the phone** by QR code and a 6-digit code (X25519 + AES-GCM). The phone stays the only holder of secrets;
  over the Internet, the link goes through a relay on one of your own servers.
- **Or standalone** — the same agent engine on the computer, with scheduled tasks, Telegram and email channels, screen
  and mouse control, a controlled browser, and verified local models (llama.cpp, Metal).
- **Infinite mode** — a borderless workspace for conversations, terminals, files, notes, missions and the AI’s browser.
  The agent sees what is placed around it.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/frame-infini-dark.webp">
  <img src="docs/brand/frame-infini-light.webp" alt="Infinite mode: conversation, note, terminal and files on one canvas" width="100%">
</picture>
</p>

<br>

## Voice and everyday life

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/phones-2-dark.webp">
  <img src="docs/brand/phones-2-light.webp" alt="Smart home, model routing, diagnostics, dark theme" width="100%">
</picture>
</p>

- **Kangaroo Live** — real-time voice conversation, with **Grok Voice** as an engine: tools called by voice, approvals
  given out loud.
- **The phone’s assistant** instead of Gemini — it sees the screen, sends messages, handles calls, calendar and settings,
  and uses other apps through a companion app. **“Hey Kangourou”** wake word, dictation everywhere.
- **Email** with a Rust IMAP/SMTP engine and phishing detection · **unified memory** of email, meetings, calendar and
  GitHub · **smart home** in local (Matter, Hue, Shelly, ESPHome, TaHoma, Tuya, IKEA) · a **full GitHub client** ·
  **meetings** · **Ubuntu on the phone**.
- **A real SSH client** — tmux, mosh rewritten in Kotlin, embedded Tailscale, hardware keys and FIDO2, post-quantum key
  exchange.

<br>

## Grok, built in

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/grok-dark.webp">
  <img src="docs/brand/grok-light.webp" alt="Grok in Kangaroo: SuperGrok sign-in, xAI API with x_search, Grok Voice, Grok Imagine, server agent" width="100%">
</picture>
</p>

### Why Grok for Builders

Kangaroo is built by one person with coding agents, so how fast it moves depends directly on model capacity. Access to
Grok would go first into building it:

- **Ship faster** — finish what’s left before real users get it: Android Auto, Kangaroo Desktop on Windows, the Play
  Store release, and agent reliability on long tasks, developing with Grok Build.
- **Make Grok the default engine** — the integration is built and working. With real capacity I can test it at scale
  (sub-agents, 24/7 missions, real-time Grok Voice), measure it and fix what needs fixing.
- **Send real feedback to SpaceXSI** — a multi-device agent using the Responses API, `x_search`, realtime Grok Voice and
  Grok Imagine stress-tests the platform in real conditions. I can report precise findings: behaviors, limits, bugs.

<br>

## Security

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/security-dark.webp">
  <img src="docs/brand/security-light.webp" alt="Secrets never reach a model, risky actions are approved, everything can be undone, outside text is data" width="100%">
</picture>
</p>

Classifier tested on ~660 real commands and 180 injection attempts · four internal penetration tests, replayed on every
build · secrets in the Android Keystore, masked in every tool output.

<br>

## Sharing

I learned almost everything I know from what others chose to share, and Kangaroo stands on open source work. Sharing
matters in every direction and at every level. Kangaroo itself stays mine, but I plan to open-source self-contained
parts others could reuse — such as the Kotlin mosh client and the wake-word engine — and to share progress on X.

## Status

**In daily use** — SSH client, Kangaroo AI on phone and servers, server agent, Missions, Kangaroo Desktop, email, voice and
dictation, Grok Voice, the phone’s assistant.
**In progress** — Android Auto, Kangaroo Desktop on Windows, the Play Store release.

<br>

<p align="center">
<sub>Every screenshot comes from the real app, with sample data. The interface shown is in French — the app speaks French, English and Chinese.<br>
Source code private for now · live demo on request · © 2026 — all rights reserved.</sub>
</p>
