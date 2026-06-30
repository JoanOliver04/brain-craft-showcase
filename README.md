<div align="center">

<img src="docs/assets/logo.png" alt="Brain Craft logo" width="120"/>

# Brain Craft

### A browser-based RPG trivia game: answer questions across eight categories, level up your character and battle your way to a final boss.

[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)

![Status](https://img.shields.io/badge/status-completed-2ea44f?style=flat-square)
![Source](https://img.shields.io/badge/source_code-private-lightgrey?style=flat-square)
![Type](https://img.shields.io/badge/showcase-portfolio-1d3a5f?style=flat-square)

<br/>

<img src="docs/screenshots/start-screen.png" alt="Brain Craft — start screen" width="100%"/>

</div>

---

> [!NOTE]
> **This is a public showcase repository.**
> The game's source code is kept **private**. This repository exists to present the product, its architecture and
> the engineering behind it — without publishing the implementation.
>
> Brain Craft is my **final project** for the second year of the Spanish higher vocational diploma in
> **Multiplatform Application Development — *Desarrollo de Aplicaciones Multiplataforma (DAM)***.

---

## Overview

Brain Craft turns a trivia quiz into a small RPG. Each question is a turn in a duel: answer correctly and you
damage the enemy, answer wrong and you take the hit. Players progress through **four phases**, each fought across
**eight knowledge categories**, earning coins to upgrade their character before facing a final boss.

It is a **client-side web game** built with vanilla JavaScript and backed by Firebase — no framework and no build
step. The browser runs the entire game; Firebase provides authentication, persistence and hosting.

| Layer | What it is |
|---|---|
| **Client** | A multi-page app of plain HTML, CSS and ES-module JavaScript. Owns all gameplay, rendering and audio. |
| **Backend (BaaS)** | Firebase — Authentication, Cloud Firestore and Storage. Owns identity, persistence and assets. |

**Eight categories:** Entertainment · Science · Literature · General Knowledge · Riddles · Music · Sports · Misc.

---

## Gameplay loop

```mermaid
flowchart LR
    A["Start screen"] --> B["Phase map<br/>(8 category nodes)"]
    B --> C["Pick a category"]
    C --> D["Roulette<br/>spins a sub-topic"]
    D --> E["Battle<br/>quiz duel vs. mini-boss"]
    E -->|win| F["Earn coins"]
    E -->|lose| G["Defeat screen"]
    F --> H["Upgrade attributes<br/>(health / damage)"]
    H --> B
    F -->|phase cleared| I["Unlock next phase"]
    I --> J["Final boss"]
```

A **roulette** picks the exact sub-topic before each battle, so the same category stays varied. Coins spent on
the **health** and **damage** attributes (three levels each, per phase) make later mini-bosses winnable. Clearing
all four phases unlocks the **final boss**.

---

## Screenshots

> A cartoon, character-driven interface: scenic phase maps, health-bar battles and an upgrade screen.

<table>
  <tr>
    <td width="50%" align="center"><strong>Phase map</strong><br/>
      <img src="docs/screenshots/phase-1-map.png" alt="Phase map with eight category nodes" width="100%"/>
    </td>
    <td width="50%" align="center"><strong>Battle — quiz duel</strong><br/>
      <img src="docs/screenshots/battle-phase-1.png" alt="Battle screen with health bars and a question" width="100%"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center"><strong>Category roulette</strong><br/>
      <img src="docs/screenshots/roulette.png" alt="Roulette selecting a sub-topic" width="100%"/>
    </td>
    <td width="50%" align="center"><strong>Attribute upgrades</strong><br/>
      <img src="docs/screenshots/upgrade-attributes.png" alt="Health and damage upgrade screen" width="100%"/>
    </td>
  </tr>
</table>

<details>
<summary><b>⚔️ Battles across the four phases</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/battle-phase-1.png" alt="Battle phase 1" width="100%"/><br/><sub>Phase 1</sub></td>
    <td align="center"><img src="docs/screenshots/battle-phase-2.png" alt="Battle phase 2" width="100%"/><br/><sub>Phase 2</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/battle-phase-3.png" alt="Battle phase 3" width="100%"/><br/><sub>Phase 3</sub></td>
    <td align="center"><img src="docs/screenshots/battle-phase-4.png" alt="Battle phase 4" width="100%"/><br/><sub>Phase 4</sub></td>
  </tr>
</table>
</details>

<details>
<summary><b>🗺️ Phase maps & progression</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/phase-2-map.png" alt="Phase 2 map" width="100%"/><br/><sub>Phase 2 map</sub></td>
    <td align="center"><img src="docs/screenshots/phase-3-map.png" alt="Phase 3 map" width="100%"/><br/><sub>Phase 3 map</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/phase-4-map.png" alt="Phase 4 map" width="100%"/><br/><sub>Phase 4 map</sub></td>
    <td align="center"><img src="docs/screenshots/phase-locked.png" alt="Locked phase" width="100%"/><br/><sub>Locked phase</sub></td>
  </tr>
</table>
</details>

<details>
<summary><b>🏆 Final boss & outcomes</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/final-boss.png" alt="Final boss intro" width="100%"/><br/><sub>Final boss</sub></td>
    <td align="center"><img src="docs/screenshots/victory.png" alt="Victory" width="100%"/><br/><sub>Victory</sub></td>
    <td align="center"><img src="docs/screenshots/defeat.png" alt="Defeat" width="100%"/><br/><sub>Defeat</sub></td>
  </tr>
</table>
</details>

<details>
<summary><b>👤 Account, stats & settings</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/login.png" alt="Login" width="100%"/><br/><sub>Login</sub></td>
    <td align="center"><img src="docs/screenshots/register.png" alt="Register" width="100%"/><br/><sub>Register</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/profile-stats.png" alt="Profile statistics" width="100%"/><br/><sub>Profile — stats per category</sub></td>
    <td align="center"><img src="docs/screenshots/settings.png" alt="Settings" width="100%"/><br/><sub>Settings — audio</sub></td>
  </tr>
</table>
</details>

---

## Key features

<table>
<tr>
<td width="33%" valign="top">

### ⚔️ RPG battles
- Each question is a turn in a duel
- Correct answers damage the enemy; wrong answers cost health
- Mini-boss per category, per phase
- A cinematic final boss

</td>
<td width="33%" valign="top">

### 🎯 Eight categories
- Entertainment, Science, Literature, General Knowledge, Riddles, Music, Sports, Misc.
- A roulette picks the sub-topic each battle
- Questions in text, image, audio and video

</td>
<td width="33%" valign="top">

### 📈 Progression
- Coins earned from victories
- Upgrade **health** and **damage** (3 levels each, per phase)
- Phases unlock in sequence
- Final boss gated behind all four

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🔐 Accounts
- Email/password and Google sign-in
- Per-user data isolated by Firestore rules
- Progress synced to the cloud

</td>
<td width="33%" valign="top">

### 📊 Statistics
- Questions answered & correct
- Overall accuracy
- Accuracy per category
- Final-boss attempts and wins

</td>
<td width="33%" valign="top">

### 🎵 Presentation
- Original art, music and sound effects
- Toggleable soundtrack & effects
- Intro and credits videos
- Particle effects on actions

</td>
</tr>
</table>

---

## Architecture

Brain Craft is a **client-only game on a Backend-as-a-Service**. The browser runs everything; Firebase handles
identity, persistence and assets. There is no application server to operate.

```mermaid
flowchart TB
    subgraph Browser["Browser · Vanilla JS (ES modules)"]
        direction TB
        PAGES["Screens<br/>start · map · roulette · battle · upgrade · profile"]
        QB["Question banks<br/>per phase & category"]
        LS["localStorage<br/>session · match state · settings"]
        FC["firebase-config.js<br/>(SDK init)"]
        PAGES --> QB
        PAGES --> LS
        PAGES --> FC
    end

    subgraph Firebase["Firebase (BaaS)"]
        direction TB
        AUTH["Authentication<br/>Email/Password · Google"]
        FS[("Cloud Firestore<br/>usuarios · estadisticas")]
        ST["Storage<br/>audio assets"]
        HOST["Hosting"]
    end

    FC --> AUTH
    FC --> FS
    FC --> ST
    Browser -. served by .- HOST
```

**State lives in two places**

| Store | Holds | Lifetime |
|---|---|---|
| **Firestore** | Progression, attributes, unlocks, statistics | Persistent, per user |
| **localStorage** | Logged-in user id, in-progress match (health, current question), audio settings | Per device / per match |

📐 **Deeper dive:** [`docs/architecture/ARCHITECTURE.md`](docs/architecture/ARCHITECTURE.md)

---

## Technology stack

| Area | Choice | Why |
|---|---|---|
| **Language** | JavaScript (ES modules) | Native browser modules; no bundler or build step. |
| **Markup / styling** | HTML5 · CSS3 | One HTML + CSS pair per screen; custom animations and layouts. |
| **Auth** | Firebase Authentication | Email/password and Google sign-in without a custom auth server. |
| **Database** | Cloud Firestore | Per-user documents for progression and statistics, secured by rules. |
| **Assets** | Firebase Storage | Streams the soundtrack and sound effects on demand. |
| **Hosting** | Firebase Hosting | Static hosting with a simple `firebase deploy` workflow. |
| **Analytics** | Firebase Analytics | Basic usage insight. |

> [!NOTE]
> No framework, no build tooling. The whole game is hand-written HTML, CSS and JavaScript loaded directly by the
> browser — a deliberate choice to work with the DOM, ES modules and the Firebase SDK without abstraction.

---

## Authentication & data security

```mermaid
flowchart LR
    A["Sign up / Sign in<br/>(email or Google)"] --> B["Firebase Authentication"]
    B --> C{"First time?"}
    C -- yes --> D["Create usuarios/{uid}<br/>+ estadisticas/{uid}"]
    C -- no --> E["Backfill any missing fields"]
    D --> F["Store uid in localStorage"]
    E --> F
    F --> G["Play — reads/writes<br/>scoped to the user's uid"]
```

- **Sign-in** uses Firebase Authentication (email/password or Google). On first sign-in the game creates the
  player's `usuarios` and `estadisticas` documents.
- **Authorization** is enforced by **Firestore security rules**: a user can only read and write documents whose
  id matches their own `auth.uid`. One player can never touch another's data.
- A small **migration step** runs on sign-in, backfilling fields that newer versions added so existing accounts
  keep working without manual data fixes.

---

## Data model

Two Firestore collections, both keyed by the Firebase Auth user id.

```mermaid
flowchart LR
    U["usuarios/{uid}"]
    E["estadisticas/{uid}"]
    U ---|"one per user"| E
```

| Collection | Holds |
|---|---|
| **`usuarios/{uid}`** | Name, coins per phase, base health/damage, upgrade levels per phase, phase-unlock flags, final-boss unlock |
| **`estadisticas/{uid}`** | Questions answered, correct answers, overall accuracy, per-category accuracy, final-boss attempts and wins |

🗄️ **Full field reference & rules:** [`docs/database/DATA-MODEL.md`](docs/database/DATA-MODEL.md)

---

## Project structure

```
Brain Craft
├── public/                         Firebase Hosting root
│   ├── index.html · inicio.html    Login, home and standalone screens
│   ├── perfil.html · ajustes.html
│   ├── src/                        Shared modules
│   │   ├── firebase-config.js      Firebase SDK initialisation
│   │   ├── autenticacion.js        Sign-up / sign-in / Google
│   │   ├── perfil.js · ajustes.js  Profile & settings logic
│   │   └── inicio.js · intro.js
│   ├── fases/                      Gameplay
│   │   ├── batallas/               Battle screens (per phase × category, + final boss)
│   │   ├── ruletas/                Category roulettes
│   │   ├── mejoraAtributos/        Attribute-upgrade screens
│   │   ├── preguntas/              Question banks per phase
│   │   ├── victoria/ · derrota/    Win / lose screens
│   │   └── fase1–4.html            Phase maps
│   ├── css/                        Per-screen stylesheets
│   └── assets/                     Images, audio, video, particles
├── firebase.json                   Hosting + Firestore config
└── firestore.rules                 Per-user access rules
```

---

## Engineering notes

A few decisions that shaped the project, and what they taught me.

- **No framework, on purpose.** Building a multi-screen game in plain ES modules meant owning the DOM, navigation
  and the Firebase SDK directly — and seeing exactly what a framework would otherwise hide.
- **Server-authoritative access, client-light backend.** With no backend of my own, data safety rests on
  **Firestore rules** that scope every read and write to the signed-in user. The rules are the security boundary,
  not the UI.
- **Resilient persistence.** Progress lives in Firestore; a match in progress is mirrored in `localStorage`, so a
  reload mid-battle resumes instead of restarting. A sign-in migration backfills new fields onto older accounts.
- **Designed around a clear data model.** Encoding phases, attributes, unlocks and per-category stats as explicit
  Firestore fields kept the gameplay logic small and made the profile screen a direct read of stored state.

---

## At a glance

| | |
|---|---|
| **Project** | Brain Craft — RPG trivia game |
| **Type** | Final project — *Desarrollo de Aplicaciones Multiplataforma (DAM)*, year 2 |
| **Stack** | Vanilla JS · HTML · CSS · Firebase (Auth · Firestore · Storage · Hosting) |
| **Status** | Completed · source code private |

<div align="center">
<br/>
<sub>Every screenshot in this repository is from the working game.</sub>
</div>
