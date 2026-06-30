# Architecture

> Part of the [Brain Craft showcase](../../README.md). The source code is private; this document describes how the
> game is structured.

Brain Craft is a **client-only web game on a Backend-as-a-Service**. All gameplay runs in the browser in vanilla
JavaScript; Firebase provides authentication, persistence, asset storage and hosting. There is no custom server.

---

## High-level view

```mermaid
flowchart TB
    subgraph Browser["Browser · Vanilla JS (ES modules)"]
        direction TB
        SCREENS["Screens (multi-page)<br/>start · phase map · roulette · battle · upgrade · profile · settings"]
        QB["Question banks<br/>preguntasFase1–4.js"]
        STATE["localStorage<br/>session · match state · audio settings"]
        CFG["firebase-config.js"]
        SCREENS --> QB
        SCREENS --> STATE
        SCREENS --> CFG
    end

    subgraph FB["Firebase"]
        AUTH["Authentication"]
        FS[("Cloud Firestore")]
        ST["Storage (audio)"]
        HOST["Hosting"]
        AN["Analytics"]
    end

    CFG --> AUTH
    CFG --> FS
    CFG --> ST
    CFG --> AN
    Browser -. served by .- HOST
```

---

## A multi-page application

Brain Craft is intentionally a **multi-page app**, not a single-page one. Each screen is its own HTML document
with a matching stylesheet and module; navigation is plain `window.location`. This mirrors the game's structure —
distinct screens for the start menu, each phase map, each roulette, each battle, the upgrade screen, and the
win/lose outcomes.

```
public/
├── index.html            Login
├── registro.html         Register
├── inicio.html           Home menu
├── intro.html            Intro video
├── perfil.html           Profile & statistics
├── ajustes.html          Settings
├── src/                  Shared ES modules
│   ├── firebase-config.js    SDK init (Auth, Firestore, Storage, Analytics)
│   ├── autenticacion.js      Sign-up / sign-in / Google + first-time provisioning
│   ├── inicio.js · intro.js
│   ├── perfil.js             Reads usuarios + estadisticas → renders stats
│   └── ajustes.js            Audio settings
└── fases/
    ├── fase1–4.html          Phase maps (8 category nodes each)
    ├── ruletas/              One roulette per category (and per phase)
    ├── batallas/             Battle screens per phase × category + final boss
    ├── mejoraAtributos/      Upgrade screens per phase
    ├── preguntas/            Question banks per phase
    ├── victoria/ · derrota/  Outcome screens
    ├── css/ · js/            Shared phase styles & logic
```

Every module imports the same initialised Firebase instances from `src/firebase-config.js`, so there is a single
SDK setup shared across the whole game.

---

## Where state lives

```mermaid
flowchart LR
    subgraph Persistent["Firestore — persistent, per user"]
        P1["Progression & attributes"]
        P2["Statistics"]
    end
    subgraph Local["localStorage — device / match"]
        L1["loggedInUserId"]
        L2["match in progress<br/>(health, current question)"]
        L3["audio settings"]
    end
```

- **Firestore** is the source of truth for everything that must survive across devices and sessions: coins,
  attribute levels, unlocked phases and all statistics.
- **localStorage** holds the signed-in user id (set at login), the audio preferences, and the **in-progress match**
  — current health, mini-boss health and question count. Because the match is mirrored locally, a mid-battle
  reload resumes rather than restarting.

---

## A battle, step by step

```mermaid
sequenceDiagram
    participant Map as Phase map
    participant Rul as Roulette
    participant Bat as Battle screen
    participant FS as Firestore
    participant LS as localStorage

    Map->>Rul: pick a category
    Rul->>Rul: spin → choose sub-topic
    Rul->>Bat: go to battle
    Bat->>FS: read base health / damage (from upgrades)
    Bat->>LS: start match (health, mini-boss, count)
    loop each question
        Bat->>Bat: correct → damage enemy · wrong → take damage
        Bat->>LS: persist match state
    end
    alt enemy defeated
        Bat->>FS: add coins · update statistics · unlock checks
        Bat->>Map: victory → return
    else player defeated
        Bat->>Map: defeat screen
    end
```

The player's effective health and damage come from upgrades stored in Firestore, so spending coins on the
upgrade screen directly changes how the next battle plays out.

---

## Cross-cutting choices

- **Single SDK initialisation** — one `firebase-config.js` exports the shared `auth`, `db` and `storage` handles.
- **Security at the data layer** — Firestore rules, not client checks, decide what a user can read or write.
- **No build step** — modules are served as-is; deployment is `firebase deploy`.
- **Media-rich questions** — a question can be plain text or carry an image, audio clip or video, rendered
  accordingly at battle time.

See also: [Data model](../database/DATA-MODEL.md)
