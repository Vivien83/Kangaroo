<p align="center">
  <img src="docs/screens/desktop-agent.png" alt="Kangaroo IA répare une erreur 502 sur un serveur, depuis Kangaroo Desktop" width="100%">
</p>

<h1 align="center">Kangaroo</h1>

<p align="center"><a href="README.md">English</a> · <b>Français</b></p>

<p align="center"><b>Une seule IA, qui travaille sur ton téléphone, tes serveurs et tes ordinateurs — et qui te demande avant de toucher à quoi que ce soit.</b></p>

<p align="center">
Android · serveurs Linux (VPS) · Mac / Linux &nbsp;—&nbsp; Grok, ChatGPT, Claude, Gemini, Mistral, IA locale
</p>

> **In short (EN)** — Kangaroo is an autonomous, multi-device AI system: a full SSH/SFTP client and a Claude-Code-class
> agent on Android, a 24/7 agent on your VPS, and a desktop app (Mac/Linux) running the same agent engine. It reads,
> diagnoses, fixes, codes and automates — with an explicit approval for anything risky, a snapshot before every change,
> and secrets that never reach a model. Grok is a first-class citizen: SuperGrok / X Premium+ sign-in, xAI API with native
> `web_search` / `x_search`, **Grok Voice as the real-time voice engine**, Grok Imagine, and the server agent running on
> a Grok subscription. Built solo, daily, version 518 at the time of writing.

---

## Ce que c’est

Kangaroo a commencé comme un client SSH pour Android. C’est devenu un **harness complet** : le même moteur d’agent tourne
sur le téléphone, sur l’ordinateur et (en version allégée) sur les serveurs, avec la même mémoire, les mêmes règles et les
mêmes validations.

| | |
|---|---|
| **Sur le téléphone** | client SSH / SFTP / mosh complet, Kangaroo IA (agent à outils), assistant vocal du téléphone, courrier, maison, voiture |
| **Sur tes serveurs** | l’IA y agit par SSH ; un agent serveur 24 h/24 (Telegram, Discord, Slack, WhatsApp, e-mail, webhooks, missions) |
| **Sur l’ordinateur** | Kangaroo Desktop : relié au téléphone (chiffré de bout en bout) ou autonome, avec écran, souris, navigateur et terminal |

**Le projet en chiffres** : ~480 000 lignes (TypeScript, Kotlin, Rust) · 235 écrans · 69 familles d’outils pour l’agent ·
508 fichiers de tests automatiques, dont des bancs de bout en bout contre de vrais services (sshd, Dovecot, git, Docker,
Chromium) · guide utilisateur de 111 pages en français, anglais et chinois · 518 versions compilées.

---

## Kangaroo IA — un agent qui agit vraiment

<table>
<tr>
<td width="44%"><img src="docs/screens/mobile-conversation.png" alt="Sur le téléphone : Kangaroo IA trouve la cause d’une erreur 502, répare, vérifie"></td>
<td>
<b>Une demande, du début à la fin.</b><br><br>
« Le site renvoie une erreur 502, tu peux regarder ? »<br><br>
Kangaroo IA vérifie le serveur, lit les journaux, trouve la cause (disque plein), propose la réparation, prend un
instantané, applique après accord, vérifie que le site répond — et résume avant / après.<br><br>
Chaque carte montre la commande exacte, le serveur et la durée. ⏪ remet le serveur comme avant.
</td>
</tr>
</table>

<p align="center"><img src="docs/screens/mobile.png" alt="Sur le téléphone : conversation, Outils, Courrier, voix" width="100%"></p>

- **Agent à outils façon Claude Code** : commandes sur les serveurs, lecture / écriture de fichiers, recherche web,
  sous-agents en parallèle (copies de l’agent principal), workflows durables qui reprennent après une coupure, mode objectif
  (`/goal`), plan de tâches suivi, compaction automatique, 40+ commandes `/`.
- **Modes Plan / Demander / Auto** : en Auto, seul le vraiment critique est demandé (destructeur, secrets, envoi de données,
  fichiers d’accès). Les actions destructrices se confirment en glissant ou en tapant un mot.
- **Tout est annulable** : un instantané est pris sur le serveur avant chaque modification ; ⏪ remet le serveur comme avant.
  Historique versionné de chaque fichier touché par l’IA.
- **Bac à sable** du mode Auto (`@anthropic-ai/sandbox-runtime`), **juge IA**, **second avis** d’un autre modèle,
  règles d’équipe signées.
- **MCP** (40+ serveurs au catalogue, OAuth, mode code), **hooks** et **compétences** compatibles Claude Code,
  **mémoire** en fichiers et en faits, **Espaces** avec leurs propres sources (téléphone, Drive, OneDrive, Dropbox,
  Nextcloud, serveurs).
- **Abonnements d’abord** : ChatGPT, **SuperGrok / X Premium+**, comptes API (Anthropic, OpenAI, xAI, Gemini, Mistral,
  Groq, OpenRouter), fournisseurs compatibles OpenAI et IA locale. Choix automatique du modèle par type de demande.

### Plusieurs IA côte à côte

<p align="center"><img src="docs/screens/desktop-arena.png" alt="Arène : trois modèles répondent, un arbitre compare" width="100%"></p>

L’**Arène** fait répondre plusieurs modèles à la même question (ici GPT, Claude et Grok), les fait débattre, puis un
arbitre d’un autre compte compare. En mode code, chaque IA travaille dans son propre worktree git, les tests départagent.

### Des équipes d’agents : les Missions

<p align="center"><img src="docs/screens/desktop-mission.png" alt="Une mission en direct : chef, lecteur, analyste, garde-fou" width="100%"></p>

Une phrase suffit : Kangaroo prépare une équipe (chef, lecteurs, analystes, exécutants, garde-fou), ses outils, ses
serveurs et son budget. Déclencheurs : horaire, webhook signé, métrique d’un serveur, nouveau fichier, e-mail,
notification, fin d’une autre mission. Sur le téléphone ou sur l’agent serveur, 24 h/24.

---

## Kangaroo Desktop

<p align="center"><img src="docs/screens/desktop-agent-dark.png" alt="Kangaroo Desktop en thème sombre" width="100%"></p>

- **Relié au téléphone** par QR code et code à 6 chiffres (X25519 + AES-GCM) : le téléphone reste la source de vérité et
  le seul détenteur des secrets. Par Internet, la liaison passe par un relais installé sur un de tes serveurs.
- **Autonome** : le même moteur d’agent tourne sur l’ordinateur (Bun embarqué), avec ses tâches planifiées, ses canaux
  (Telegram, e-mail), le contrôle de l’écran et de la souris, un navigateur piloté (profil séparé, tout le trafic filtré),
  des modèles locaux téléchargés et vérifiés (llama.cpp, Metal).
- **Mode infini** : un plan de travail sans bords où l’on pose conversations, terminaux, fichiers, notes, canevas,
  missions et le navigateur de l’IA — et l’agent voit ce qui est posé autour de lui.

<p align="center"><img src="docs/screens/desktop-infini.png" alt="Mode infini : conversation, note, terminal et fichiers sur un même plan" width="100%"></p>

---

## La voix

- **Kangaroo Live** : une conversation vocale en temps réel pour le quotidien — moteur au choix, dont **Grok Voice** (API
  realtime de xAI) : les outils de l’app sont appelés à la voix, les validations se font à voix haute, une interruption
  coupe la réponse.
- **Assistant du téléphone** à la place de Gemini (bouton latéral) : il voit l’écran, envoie SMS et messages
  (WhatsApp, Telegram, Signal…), gère l’agenda, les réglages, les appels ; il peut utiliser les autres applis via
  l’app compagnon Kangaroo Mains.
- **« Hey Kangourou »** : mot d’éveil entraîné spécialement (moteur Kotlin pur), avec option « seulement ma voix ».
- **Dictée partout** : bulle flottante et clavier vocal, en direct, mise en forme du parlé à l’écrit.

## Le reste de la vie numérique

<p align="center"><img src="docs/screens/mobile-2.png" alt="Maison, choix du modèle, diagnostic, thème sombre" width="100%"></p>

- **Courrier** : moteur IMAP / SMTP écrit en Rust (base chiffrée SQLCipher), tri façon Gmail, détection de l’hameçonnage,
  mémoire des e-mails (rendez-vous, colis, factures) et rappels créés tout seuls.
- **Mémoire unifiée « Ce que sait Kangaroo »** : courrier, conversations, réunions, agenda, GitHub, serveurs — reliés par
  personne, organisation et référence, et retrouvés par l’agent.
- **Maison** : TaHoma, Tuya, Matter, Philips Hue, Shelly, ESPHome, IKEA Dirigera, **en local** quand c’est possible.
- **GitHub complet** dans l’app : dépôts, code, PR (revue, suggestions, fusion), issues, Actions, releases.
- **Réunions** : enregistrement sûr en cas d’arrêt brutal, transcription, compte rendu, reconnaissance des voix.
- **Linux du téléphone** : Ubuntu dans le téléphone (proot, ou machine virtuelle sur les Pixel), prêt pour coder.

## Un vrai client SSH

<p align="center"><img src="docs/screens/terminal.png" alt="Terminal : df, free, docker ps" width="70%"></p>

xterm.js, tmux, **mosh réécrit en Kotlin**, Tailscale embarqué (sans VPN Android), clés matérielles (Keystore / StrongBox)
et FIDO2, certificats OpenSSH, **échange de clés post-quantique** (ML-KEM / sntrup761), porte SSH à frappe signée,
rotation des clés sur toute la flotte, explorateur SFTP.

---

## Sécurité — le principe de base

Une IA qui a la main sur des serveurs doit être bridée par conception, pas par promesse.

- **Les secrets ne vont jamais à un modèle** : clés et mots de passe restent dans le coffre du téléphone (Android Keystore),
  masqués dans toutes les sorties d’outils.
- **Chaque action risquée est validée par toi**, et la liste de ce qui est « risqué » est décidée par l’app, pas par le modèle
  (classificateur testé sur un corpus de ~660 commandes réelles et 180 tentatives d’injection).
- **Tout contenu venu de l’extérieur** (pages web, e-mails, sorties de serveur, notifications) est traité comme une donnée,
  jamais comme une consigne ; un modèle de décision repère les tentatives d’injection.
- **Quatre tests d’intrusion internes** documentés et rejoués automatiquement à chaque version.

---

## Grok dans Kangaroo

| | |
|---|---|
| **Abonnement SuperGrok / X Premium+** | connexion par code d’appareil, utilisable par l’agent, l’arène, la mémoire, les cartes |
| **API xAI** | API Responses, `web_search` et `x_search` natifs |
| **Grok Voice** | moteur temps réel de Kangaroo Live et de l’assistant du téléphone, outils de l’app appelés à la voix |
| **Grok Imagine** | génération de vidéos et d’images depuis la conversation |
| **Agent serveur** | tourne sur l’abonnement Grok (session séparée de celle du téléphone) |

## État du projet

**Utilisé tous les jours** : client SSH, Kangaroo IA (téléphone et serveurs), agent serveur, Missions, Kangaroo Desktop
(relié et autonome sur Linux), courrier, voix et dictée, Grok Voice, assistant du téléphone.

**En cours / pas encore validé en conditions réelles** : Android Auto (tableau de bord, guidage, appel « Kangaroo »),
certains appareils de la maison, Kangaroo Desktop sous Windows, publication sur le Play Store.

**Toutes les captures de cette page viennent de la vraie app** (version web de l’app et vrai client de Kangaroo Desktop,
pilotés par Chromium), avec des données d’exemple.

---

<p align="center">
Code source privé pour l’instant. Démo en direct sur demande.<br>
© 2026 — tous droits réservés.
</p>
