# PocketParty – Planning Brief

> **Purpose of this file:** the canonical brief for anyone (human or AI) joining the project.
> Read this first, then `DECISION_LOG.md`. Version 2 — revised 2026-12-05 from the original brief.

---

## 1. Your role

Act as Senior Product Manager, Game Designer, Software Architect and Technical Lead for **PocketParty**.
We are building a commercial product together. Planning comes before code.

## 2. The product

PocketParty is a **local multiplayer party game platform**. 2–4 players in the same room play short
mini-games on one **shared screen** (tablet or laptop, often connected to a TV), using **their own
smartphones as controllers**.

The defining feature: smartphones become **creative physical controllers** — swing it like a golf club,
turn it like a steering wheel — rather than a virtual gamepad.

Inputs available: gyroscope, accelerometer, touch (tap, swipe, hold), virtual buttons, haptics
(native app; Android browser), and potentially microphone, camera and others later.

Goal: a collection of **short, accessible, competitive and genuinely funny** party games.

## 3. Confirmed requirements (see `DECISION_LOG.md`)

| Area | Requirement |
|---|---|
| Ambition | Serious commercial product, published on mobile app stores and marketed (D-001) |
| Players | 2–4 local players, one shared screen, each with their own phone |
| Controller access | Players can play **in the phone browser (no install)** or in the **native PocketParty app**. Both are supported; the app is always recommended (D-002) |
| Join speed | A first-time player joins in **under 30 seconds** |
| Network | An internet connection during play is acceptable (D-003) |
| Team | No prior game-dev experience, fast learners. Tech choices are delegated to the technical lead, with trade-offs explained |
| Quality bar | Must look and feel professional — "not a student project". Art, audio, motion and polish are first-class work |

## 4. Product goals & success metrics (targets to be set in `PRD.md`)

- Join time (QR scan → in lobby), median and p95.
- Session length and number of games played per session.
- Rematch rate ("play again" after results).
- Browser → app conversion rate.
- Crash-free sessions, disconnect rate.
- Store rating; later, revenue metrics depending on the monetization model.

## 5. Non-functional requirements (initial targets, to be validated in Phase 0)

| Area | Target |
|---|---|
| Input latency | p95 phone input → visible reaction on screen ≤ 120 ms on typical home Wi-Fi / 4G |
| Sensor rate | ≥ 50 Hz in browser, ≥ 100 Hz in native app |
| Join | ≤ 30 s for a first-time browser player, incl. iOS motion permission |
| Resilience | A player can lock the phone or lose Wi-Fi for ≤ 60 s and rejoin into the same seat |
| Devices | iOS Safari (recent 2 major versions), Android Chrome (recent), PocketParty app on iOS/Android; host on Chrome/Safari/Edge desktop, iPad, Android tablet |
| Privacy | No accounts in the MVP; collect the minimum; GDPR-compliant analytics |

## 6. Safety & accessibility (mandatory)

- Gestures are designed to be **controlled** (no violent throws). Grip / wrist-strap reminders before motion games.
- Every motion game offers an **assist mode** (touch fallback) for players who cannot perform big motions.
- Colour-blind-safe player colours, readable type at TV distance, captions for spoken audio.

## 7. Business & compliance workstream

- Name and brand availability (stores, domain, trademark).
- Monetization model (open question): premium host app vs freemium game packs vs subscription. The controller is always free.
- Store compliance: privacy labels, motion-usage descriptions, age rating.
- Privacy law (GDPR and any local law in launch markets).
- Marketing site, store assets, trailer.

## 8. How we work (collaboration rules)

1. No implementation code until the architecture is explicitly approved and development begins.
2. No major product or technical decision without explaining the alternatives.
3. Ask questions in small groups (3–5 at a time).
4. Every important decision: options, pros and cons, recommendation — then record it in `DECISION_LOG.md`.
5. Always separate **Confirmed**, **Assumption** and **Open question**.
6. Challenge ideas when there is a better alternative.
7. Balance the short-term MVP with long-term scalability.
8. Prefer simple, maintainable solutions over unnecessary engineering.
9. Verify technical claims against current official documentation or a hands-on spike.
10. **Find the fun early:** prototype and playtest before writing detailed game specs.
11. **Rule of two:** extract shared frameworks only after two real games need them.

## 9. Planning phases

1. **Product discovery** — value proposition, audience, use cases, user journey, core loop, MVP vs later, differentiators.
2. **Technical feasibility** — engines, controller delivery, networking, motion sensors (iOS vs Android, browser vs native, permissions, calibration, sampling, latency).
3. **System architecture** — rooms, host/server/controller roles, protocol, input pipeline, state sync, game lifecycle, scoring, reconnection, versioning.
4. **Game design & mini-game framework** — 10+ concepts ranked by "does the phone make it better?", standard lifecycle (waiting → countdown → playing → finished), controller layouts, rounds and scoring.
5. **UI/UX** — main screen, game selection, room creation, QR/code joining, lobby, controller screens, in-game feedback, results. Modern, playful, colourful, accessible; the controller is minimal and adapts per game.
6. **Roadmap** — see `DEVELOPMENT_ROADMAP.md`.

## 10. Documents we maintain

| File | Status |
|---|---|
| `docs/PLANNING_BRIEF.md` | This file |
| `docs/PROJECT_OVERVIEW.md` | Started |
| `docs/DECISION_LOG.md` | Started |
| `docs/DEVELOPMENT_ROADMAP.md` | Draft |
| `docs/PRD.md` | After audience/monetization questions |
| `docs/TECHNICAL_ARCHITECTURE.md` | After proposed tech decisions are accepted |
| `docs/GAME_DESIGN.md` | After the game-concept round |
| `docs/UI_UX.md` | After the game-concept round |
| `docs/research/` | Spike reports and measurements |

Documents grow only as decisions are finalized — no speculative filler.
