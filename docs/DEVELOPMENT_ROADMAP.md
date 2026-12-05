# PocketParty – Development Roadmap

_Status: **Draft** · Last updated: 2026-12-05_

Principles: risk first, find the fun early, rule of two for frameworks, keep the MVP simple.
Durations are estimates and will be revised once team size and timeline are known.

---

## Phase 0 — Risk spikes (1–2 weeks)
- **Objectives:** prove motion sensors, latency and joining on real devices before committing to the architecture.
- **Deliverables:** throwaway prototypes; latency measurements (Colyseus vs Cloudflare Durable Objects); iOS permission and wake-lock flow; swing and tilt detection experiments; report in `docs/research/`.
- **Dependencies:** 5+ test phones (iOS + Android, old + new), a hosted HTTPS test endpoint.
- **Risks:** browser sensor quality varies by device; iOS permission friction; relay latency in some regions.
- **Acceptance criteria:** p95 input-to-screen ≤ 120 ms; first-time browser join ≤ 30 s; reliable swing detection on all test devices; proposed decisions D-004 – D-012 confirmed or revised.

## Phase 1 — Platform core
- **Objectives:** the multiplayer backbone and the browser controller.
- **Deliverables:** room creation and codes; QR join; lobby; browser controller with layouts; shared protocol package with versioning; reconnection; **virtual controller simulator** (desktop browser, keyboard/mouse emulates tilt and swing).
- **Dependencies:** Phase 0 decisions.
- **Risks:** reconnection edge cases; scope creep into game work.
- **Acceptance criteria:** 4 players join, leave and rejoin without breaking the session; full dev loop possible without phones.

## Phase 2 — Game #1: Tilt Racing (vertical slice)
- **Objectives:** first playable continuous-input game with near-final quality on a small scope.
- **Deliverables:** one track, 4 cars, steering via tilt, results screen, first art and audio direction pass.
- **Dependencies:** Phase 1.
- **Risks:** steering feel; motion sickness from camera; art direction not yet set.
- **Acceptance criteria:** in playtests, 4 people finish races and ask for a rematch.

## Phase 3 — Game #2: Golf Swing
- **Objectives:** first gesture-based game; the riskiest sensor work.
- **Deliverables:** swing gesture module with calibration; a mini-golf course; assist mode (touch fallback).
- **Dependencies:** Phase 1; Phase 0 gesture findings.
- **Risks:** swings feel unfair across devices; safety (phones thrown).
- **Acceptance criteria:** after calibration, testers rate the swing as fair across devices; grip warnings in place.

## Phase 4 — Mini-game framework + party mode
- **Objectives:** extract what games 1 and 2 share.
- **Deliverables:** mini-game lifecycle (waiting → countdown → playing → finished), layout library, rounds, scoring, results, party scoreboard, party-leader menu control.
- **Dependencies:** Phases 2 and 3.
- **Risks:** over-engineering.
- **Acceptance criteria:** game #3 is built on the framework in clearly less time than games 1–2.

## Phase 5 — Content + quality pass
- **Objectives:** reach MVP content and a professional look.
- **Deliverables:** 3 → 5 games; art direction and UI design system; audio; juice (animation, particles, feedback); localization setup; accessibility and assist mode in every game.
- **Dependencies:** Phase 4; art/audio resources.
- **Risks:** art budget; inconsistency between games.
- **Acceptance criteria:** internal "would we pay for this?" review passes; accessibility checklist passes.

## Phase 6 — Native apps + store readiness
- **Objectives:** ship-quality apps.
- **Deliverables:** Capacitor controller app (haptics, native sensors, keep-awake, universal links); tablet host apps; analytics and crash reporting; privacy policy, store listings, privacy labels, age rating.
- **Dependencies:** Phase 5; developer accounts (Apple, Google); domain.
- **Risks:** store review rejections; version skew between app and host.
- **Acceptance criteria:** TestFlight and Play internal builds pass review checklists; old app versions are handled gracefully.

## Phase 7 — Closed beta → launch
- **Objectives:** validate with real groups and launch.
- **Deliverables:** external playtests; metrics dashboard; marketing site; trailer; soft launch.
- **Dependencies:** Phase 6.
- **Risks:** weak retention; discoverability.
- **Acceptance criteria:** metric targets defined in `PRD.md` are met.

## Future
More games; desktop / Steam / TV host; offline LAN mode; 5–8 players; audience mode; game packs and monetization; accounts and stats.
