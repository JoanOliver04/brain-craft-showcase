# Data model

> Part of the [Brain Craft showcase](../../README.md). The source code is private. The fields below are documented
> from the data the game actually reads and writes in Cloud Firestore.

Brain Craft stores everything in **Cloud Firestore** under two collections, each document keyed by the player's
Firebase Authentication user id (`uid`).

```mermaid
flowchart LR
    A["usuarios/{uid}"] ---|"one-to-one"| B["estadisticas/{uid}"]
```

---

## `usuarios/{uid}` — progression & character

| Field | Type | Meaning |
|---|---|---|
| `nombre` | string | Display name |
| `correo` | string | Email |
| `monedasFase1`…`monedasFase4` | number | Coins earned, per phase |
| `monedasBoss` | number | Coins from the final boss |
| `vidaFase1` | number | Base health (starts at 100) |
| `danoFase1` | number | Base damage (starts at 20) |
| `nivelVidaFase1`…`nivelVidaFase4` | number | Health upgrade level per phase (0–3) |
| `nivelDanoFase1`…`nivelDanoFase4` | number | Damage upgrade level per phase (0–3) |
| `fase_2_desbloqueada` | boolean | Phase 2 unlocked |
| `fase_3_desbloqueada` | boolean | Phase 3 unlocked |
| `fase_4_desbloqueada` | boolean | Phase 4 unlocked |
| `finalboss_desbloqueado` | boolean | Final boss unlocked |

**Upgrade rule.** Each health or damage upgrade costs **10 coins** and raises that attribute's level by one, up to
**3 levels**. A health upgrade adds **+15** health; a damage upgrade adds **+5** damage.

---

## `estadisticas/{uid}` — statistics

| Field | Type | Meaning |
|---|---|---|
| `totalPreguntasContestadas` | number | Questions answered |
| `respuestasCorrectas` | number | Correct answers |
| `porcentajeAciertos` | number | Overall accuracy (%) |
| `intentosFinalBoss` | number | Final-boss attempts |
| `ganadosFinalBoss` | number | Final-boss wins |
| `porTematica` | map | Accuracy per category |

`porTematica` holds one entry per category — Entretenimiento, Ciencias, Literatura, CulturaGeneral, Acertijos,
Musica, Deportes, Varios — each with a `porcentajeAciertos`. The profile screen is a direct read of these two
documents.

---

## Question banks

Questions are **bundled with the client**, one module per phase (`preguntasFase1–4.js`), grouped by category and
sub-topic. A question is an object with a prompt, options and the correct answer, and may instead carry an image,
audio or video for media-based rounds.

```js
{
  pregunta: "…",
  opciones: ["…", "…", "…", "…"],
  respuestaCorrecta: "A"
}
```

---

## Security rules

Access is locked to the document owner. A signed-in user can only read or write their own `usuarios` and
`estadisticas` documents:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /estadisticas/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

This is the game's security boundary: there is no path for one player to access another's progression or stats.

See also: [Architecture](../architecture/ARCHITECTURE.md)
