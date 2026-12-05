<p align="center">
  <img src="docs/screens/desktop-agent.png" alt="Kangaroo AI fixing a 502 error on a server, from Kangaroo Desktop" width="100%">
</p>

<h1 align="center">Kangaroo</h1>

<p align="center"><b>English</b> · <a href="README.fr.md">Français</a></p>

<p align="center"><b>One AI that works across your phone, your servers and your computers — and asks before it touches anything.</b></p>

<p align="center">
Android · Linux servers (VPS) · Mac / Linux desktop &nbsp;—&nbsp; Grok, ChatGPT, Claude, Gemini, Mistral, local models
</p>

> The full source is private for now. A live demo is available anytime.
> Every screenshot on this page comes from the real app (the app's web build and the real Kangaroo Desktop client,
> driven by Chromium), with sample data.

---

## What it is

Kangaroo is an **autonomous, multi-device AI system**. The same agent engine runs on the phone, on the computer and
(in a lighter form) on your servers, with the same memory, the same rules and the same approvals. It started as an SSH
client for Android and grew into a full agent harness: it reads, diagnoses, fixes, codes and automates.

| | |
|---|---|
| **On the phone** | full SSH / SFTP / mosh client, Kangaroo AI (tool-using agent), the phone's voice assistant, email, smart home, car |
| **On your servers** | the AI acts over SSH; a 24/7 server agent (Telegram, Discord, Slack, WhatsApp, email, webhooks, missions) |
| **On the computer** | Kangaroo Desktop: linked to the phone (end-to-end encrypted) or standalone, with screen, mouse, browser and terminal |

**Scale**: ~480,000 lines (TypeScript, Kotlin, Rust) · 235 screens · 69 tool families for the agent · 508 automated
test files, including end-to-end tests against real services (sshd, Dovecot, git, Docker, Chromium) · a 111-page user
guide in French, English and Chinese · 4 internal penetration tests · 518 builds. Built solo, every day, with coding agents.

---

## Kangaroo AI — an agent that actually does the work

<table>
<tr>
<td width="44%"><img src="docs/screens/mobile-conversation.png" alt="On the phone: Kangaroo AI finds the cause of a 502 error, fixes it, checks it"></td>
<td>
<b>One request, start to finish.</b><br><br>
"The shop site returns a 502 since this morning, can you look at prod?"<br><br>
Kangaroo AI checks the server, reads the logs, finds the cause (disk full), proposes the fix, takes a snapshot,
applies it after approval, checks that the site answers — and sums up before / after.<br><br>
Every card shows the exact command, the server and the duration. ⏪ puts the server back as it was.<br><br>
<i>(The interface is in French: the app speaks French, English and Chinese.)</i>
</td>
</tr>
</table>

<p align="center"><img src="docs/screens/mobile.png" alt="On the phone: conversation, Tools, Mail, Voice" width="100%"></p>

- **A tool-using agent in the spirit of Claude Code**: commands on servers, reading and writing files, web search,
  parallel sub-agents, durable workflows that resume after a cut, goal mode (`/goal`), a tracked task plan, automatic
  compaction, 40+ slash commands.
- **Plan / Ask / Auto modes**: in Auto, only what is truly critical is asked (destructive, secrets, data leaving,
  access files). Destructive actions are confirmed by sliding or typing a word.
- **Everything can be undone**: a snapshot is taken on the server before every change; ⏪ restores it. Versioned history
  of every file the AI touched.
- **Sandbox** for Auto mode (`@anthropic-ai/sandbox-runtime`), **AI judge**, **second opinion** from another model,
  signed team rules.
- **MCP** (40+ servers in the catalog, OAuth, code mode), Claude-Code-compatible **hooks** and **skills**, **memory**
  in files and facts, **Spaces** with their own sources (phone, Drive, OneDrive, Dropbox, Nextcloud, servers).
- **Subscriptions first**: ChatGPT, **SuperGrok / X Premium+**, API accounts (Anthropic, OpenAI, xAI, Gemini, Mistral,
  Groq, OpenRouter), OpenAI-compatible providers and local models. Automatic model choice per kind of request.

### Several AIs side by side

<p align="center"><img src="docs/screens/desktop-arena.png" alt="Arena: three models answer, a judge compares" width="100%"></p>

The **Arena** asks several models the same question (here GPT, Claude and Grok), lets them debate, then a judge from
another account compares. In code mode, each AI works in its own git worktree and the tests decide.

### Teams of agents: Missions

<p align="center"><img src="docs/screens/desktop-mission.png" alt="A live mission: lead, reader, analyst, guard" width="100%"></p>

One sentence is enough: Kangaroo prepares a team (lead, readers, analysts, actors, guard), its tools, its servers and its
budget. Triggers: schedule, signed webhook, a server metric, a new file, an email, a notification, the end of another
mission. On the phone or on the server agent, 24/7.

---

## Kangaroo Desktop

<p align="center"><img src="docs/screens/desktop-agent-dark.png" alt="Kangaroo Desktop, dark theme" width="100%"></p>

- **Linked to the phone** by QR code and a 6-digit code (X25519 + AES-GCM): the phone stays the source of truth and the
  only holder of secrets. Over the Internet, the link goes through a relay on one of your own servers.
- **Standalone**: the same agent engine runs on the computer (embedded Bun), with its scheduled tasks, channels
  (Telegram, email), screen and mouse control, a controlled browser (separate profile, all traffic filtered), and local
  models downloaded and verified (llama.cpp, Metal).
- **Infinite mode**: a borderless workspace where you place conversations, terminals, files, notes, canvases, missions
  and the AI's browser — and the agent sees what is placed around it.

<p align="center"><img src="docs/screens/desktop-infini.png" alt="Infinite mode: a conversation, a note, a terminal and files on one canvas" width="100%"></p>

---

## Voice

- **Kangaroo Live**: a real-time voice conversation for everyday use — engine of your choice, including **Grok Voice**
  (xAI realtime API): the app's tools are called by voice, approvals are given out loud, speaking over it interrupts.
- **The phone's assistant** instead of Gemini (side button): it sees the screen, sends SMS and messages (WhatsApp,
  Telegram, Signal…), handles the calendar, settings and calls; it can use other apps through the companion app.
- **"Hey Kangourou"**: a custom-trained wake word (pure Kotlin engine), with an optional "only my voice".
- **Dictation everywhere**: floating bubble and voice keyboard, live, turning speech into clean writing.

## The rest of your digital life

<p align="center"><img src="docs/screens/mobile-2.png" alt="Smart home, model choice, diagnostics, dark theme" width="100%"></p>

- **Email**: IMAP / SMTP engine written in Rust (SQLCipher-encrypted store), Gmail-style sorting, phishing detection,
  a memory of your emails (appointments, parcels, bills) and reminders created on their own.
- **Unified memory "What Kangaroo knows"**: email, conversations, meetings, calendar, GitHub, servers — linked by person,
  organization and reference, and found again by the agent.
- **Smart home**: TaHoma, Tuya, Matter, Philips Hue, Shelly, ESPHome, IKEA Dirigera — **locally** whenever possible.
- **A full GitHub client** in the app: repositories, code, PRs (review, suggestions, merge), issues, Actions, releases.
- **Meetings**: recording that survives a crash, transcription, minutes, voice recognition.
- **Linux on the phone**: Ubuntu inside the phone (proot, or a virtual machine on Pixel), ready to code.

## A real SSH client

<p align="center"><img src="docs/screens/terminal.png" alt="Terminal: df, free, docker ps" width="70%"></p>

xterm.js, tmux, **mosh rewritten in Kotlin**, embedded Tailscale (no Android VPN), hardware keys (Keystore / StrongBox)
and FIDO2, OpenSSH certificates, **post-quantum key exchange** (ML-KEM / sntrup761), a signed knock-to-open SSH door,
key rotation across the whole fleet, SFTP explorer.

---

## Security — the ground rule

An AI with its hands on servers must be restrained by design, not by promise.

- **Secrets never go to a model**: keys and passwords stay in the phone's vault (Android Keystore) and are masked in
  every tool output.
- **Every risky action is approved by you**, and what counts as "risky" is decided by the app, not by the model
  (classifier tested on a corpus of ~660 real commands and 180 injection attempts).
- **Anything from outside** (web pages, emails, server output, notifications) is treated as data, never as instructions;
  a decision model flags injection attempts.
- **Four internal penetration tests**, documented and replayed automatically on every build.

---

## Grok in Kangaroo

| | |
|---|---|
| **SuperGrok / X Premium+ subscription** | device-code sign-in, used by the agent, the Arena, memory, cards |
| **xAI API** | Responses API, native `web_search` and `x_search` |
| **Grok Voice** | real-time engine of Kangaroo Live and of the phone's assistant, app tools called by voice |
| **Grok Imagine** | images and videos from the conversation |
| **Server agent** | runs on the Grok subscription (a session separate from the phone's) |

## Why Grok for Builders

Kangaroo is built by one person with coding agents, so how fast it moves depends directly on model capacity. Access to
Grok would go first into building it:

- **Ship faster** — finish what's left before real users get it: Android Auto, Kangaroo Desktop on Windows, the Play
  Store release, and agent reliability on long tasks, developing with Grok Build.
- **Make Grok the default engine** — the integration is built and working. With real capacity I can test it at scale
  (sub-agents, 24/7 missions, real-time voice with Grok Voice), measure it and fix what needs fixing, so Grok becomes
  Kangaroo's default rather than one option among many.
- **Send real feedback to xAI** — a multi-device agent using the Responses API, `x_search`, realtime Grok Voice and Grok
  Imagine stress-tests the platform in real conditions. I can report precise findings: behaviors, limits, bugs.

## Sharing

I learned almost everything I know from what others chose to share, and Kangaroo stands on open source work. Sharing
matters in every direction and at every level. Kangaroo itself stays mine, but I plan to open-source self-contained
parts others could reuse, such as the Kotlin mosh client and the wake-word engine. I'll also share progress on X:
demos, updates, and what I learn building with Grok.

## Status

**In daily use**: SSH client, Kangaroo AI (phone and servers), server agent, Missions, Kangaroo Desktop (linked, and
standalone on Linux), email, voice and dictation, Grok Voice, the phone's assistant.

**In progress / not yet validated in real conditions**: Android Auto (dashboard, navigation, "call Kangaroo"), some
smart home devices, Kangaroo Desktop on Windows, the Play Store release.

---

<p align="center">
Source code private for now. Live demo on request.<br>
© 2026 — all rights reserved.
</p>
