# PocketParty

**Your phones are the controllers.**

PocketParty is a local multiplayer party game platform. 2–4 players gather around one shared screen
(a laptop or tablet, often on a TV) and play short mini-games using their **smartphones as physical
motion controllers** — swing your phone like a golf club, turn it like a steering wheel.

Scan the QR code, and you're in. No gamepads, no setup.

---

## Status

🧭 **Planning phase.** No application code yet. We are defining the product and the architecture
before development starts. See [`docs/`](docs/).

## How it works (planned)

```
 Phones (browser or PocketParty app)        Cloud relay              Shared screen (host)
 ┌──────────────────────────┐                ┌────────────┐           ┌──────────────────────┐
 │ motion sensors + touch   │  input events  │ rooms,     │  inputs   │ runs the mini-games  │
 │ on-device gesture detect │ ─────────────► │ codes,     │ ────────► │ lobby, scores,       │
 │ adaptive controller UI   │ ◄───────────── │ reconnect  │ ◄──────── │ results              │
 └──────────────────────────┘  layout/haptic └────────────┘   state   └──────────────────────┘
```

- **Join:** scan a QR code or type a 4-letter room code. The app opens if installed; otherwise the
  browser controller works instantly.
- **Controller:** one web codebase served in the browser and packaged as a native app (the app adds
  haptics and higher-rate sensors).
- **Host:** the shared screen runs the game simulation; the server only manages rooms and relays messages.

Proposed stack (pending approval): TypeScript · Phaser + React · Capacitor · Node.js + Colyseus.
Details and alternatives: [`docs/DECISION_LOG.md`](docs/DECISION_LOG.md).

## Documentation

| Document | Contents |
|---|---|
| [Planning Brief](docs/PLANNING_BRIEF.md) | The canonical brief — start here |
| [Project Overview](docs/PROJECT_OVERVIEW.md) | Vision, audience, competitors, confirmed vs open |
| [Decision Log](docs/DECISION_LOG.md) | Every product and technical decision with alternatives |
| [Development Roadmap](docs/DEVELOPMENT_ROADMAP.md) | Phases, deliverables, risks, acceptance criteria (draft) |
| [Product Requirements](docs/PRD.md) | User stories with acceptance criteria, non-functional targets |
| [Contributing](CONTRIBUTING.md) | Workflow, pull requests, definition of done |
| `docs/research/` | Spike reports and measurements |

Coming as decisions are finalized: `TECHNICAL_ARCHITECTURE.md`, `GAME_DESIGN.md`, `UI_UX.md`.

## Roadmap at a glance

0. Risk spikes — sensors, latency, joining on real devices
1. Platform core — rooms, lobby, browser controller, reconnection, controller simulator
2. Game #1 — Tilt Racing
3. Game #2 — Golf Swing
4. Mini-game framework + party mode
5. Content & quality pass (5 games, art, audio)
6. Native apps & store readiness
7. Closed beta → launch

## License

Copyright © 2026 PocketParty. All rights reserved.
This is proprietary software; no license is granted to use, copy, modify or distribute it.
