# PocketParty – Decision Log

Each decision has an ID, date, status, the options considered, the decision and its consequences.

**Statuses:** `Accepted` (confirmed by the team) · `Proposed` (recommended by the technical lead, awaiting team approval) · `Superseded` (replaced by a later decision — never delete entries).

| ID | Decision | Status |
|---|---|---|
| D-001 | Commercial product for mobile stores | Accepted |
| D-002 | Browser controller + native app, app recommended | Accepted |
| D-003 | Internet connection required during play | Accepted |
| D-004 | TypeScript across the whole stack | Proposed |
| D-005 | Host: web app with Phaser (games) + React (menus) | Proposed |
| D-006 | Native apps via Capacitor (one web codebase) | Proposed |
| D-007 | Cloud relay server: Node.js + Colyseus over WSS | Proposed |
| D-008 | Host-authoritative game simulation | Proposed |
| D-009 | Join via QR + 4-letter code + universal links | Proposed |
| D-010 | Gesture processing on the phone; semantic input events | Proposed |
| D-011 | Server-driven controller layouts | Proposed |
| D-012 | No accounts in MVP; reconnect token, 60 s seat hold | Proposed |

---

## D-001 — Commercial product for mobile stores
- **Date:** 2026-12-05 · **Status:** Accepted
- **Options:** hobby / portfolio / commercial / pitch MVP.
- **Decision:** Commercial. PocketParty will be published on mobile app stores and marketed.
- **Consequences:** Plan includes business & compliance, analytics, store readiness, brand checks and a high art/audio quality bar.

## D-002 — Browser controller and native app, app recommended
- **Date:** 2026-12-05 · **Status:** Accepted
- **Options:**
  - Browser only — instant join, but no iPhone haptics and fewer native capabilities.
  - Native app only — best sensors and haptics, but an install breaks the < 30 s join goal.
  - **Both** — browser for instant joining, app for the best experience.
- **Decision:** Support both. The product always recommends the app.
- **Consequences:** Controller should share one codebase across browser and app (see D-006). Protocol must tolerate older app versions (versioning on join).

## D-003 — Internet connection required during play
- **Date:** 2026-12-05 · **Status:** Accepted
- **Options:** cloud relay (internet) / local network only / cloud now, LAN later.
- **Decision:** Internet is acceptable; use a cloud relay.
- **Consequences:** Gives HTTPS/WSS out of the box, which browsers require for motion sensors. An offline LAN mode stays a possible future feature.

## D-004 — TypeScript across the whole stack
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:**
  - **TypeScript everywhere** — one language and toolchain; shared protocol types between host, controller, server.
  - Unity (C#) host + web controller — strong 3D/native perf; two languages, heavy WebGL builds.
  - Godot host + web controller — free and light; two languages, smaller ecosystem.
- **Recommendation:** TypeScript everywhere. A web controller is required anyway (D-002), so a TS host avoids a second language for a beginner team.
- **Consequences:** Very ambitious 3D games would be harder; mitigated by a stylized 2D/2.5D art direction and three.js where needed.

## D-005 — Host: web app with Phaser + React
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:** Phaser / PixiJS / three.js / Babylon.js for games; React or similar for menus.
- **Recommendation:** Phaser for mini-games (scenes, physics, tweens, audio, input in one framework), React for lobby/menus/results UI.
- **Consequences:** Runs in any laptop browser; packaged for tablets with Capacitor (D-006).

## D-006 — Native apps via Capacitor
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:** Capacitor (wrap the web app) / React Native / Flutter / fully native Swift + Kotlin.
- **Recommendation:** Capacitor. The browser controller and app controller become one codebase; native plugins add haptics, high-rate sensors (CoreMotion/SensorManager) and keep-awake. The same approach packages the host for iPad/Android tablets.
- **Consequences:** Verify native sensor rate and store-review rules for web-content updates during Phase 0/6.

## D-007 — Cloud relay: Node.js + Colyseus over WSS
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:**
  - **Colyseus** — game-oriented rooms, reconnection, messaging; TypeScript-first.
  - Cloudflare Durable Objects / PartyServer — edge-located rooms, low cost; less game-specific.
  - Plain `ws` / Socket.IO — full control, more to build.
  - WebRTC peer-to-peer — lowest latency; needs signalling + STUN/TURN; unnecessary at our latency budget.
- **Recommendation:** Colyseus, with Cloudflare Durable Objects benchmarked in the Phase 0 latency spike.
- **Consequences:** Needs hosting with WebSocket support close to players' regions.

## D-008 — Host-authoritative game simulation
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:** server-authoritative games / **host-authoritative games** / peer-to-peer.
- **Recommendation:** The host (shared screen) runs the game simulation; the server owns rooms, membership and sessions and relays messages.
- **Consequences:** Games are written once, in the host. The server stays thin and cheap. If the host disconnects the session pauses (acceptable — it is the screen). Cheating is irrelevant in a local party.

## D-009 — Joining: QR + room code + universal links
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:** QR only / code only / **both**.
- **Recommendation:** The QR encodes `https://<domain>/j/ABCD`; a 4-letter code can be typed as a fallback. Universal Links (iOS) / App Links (Android) open the app if installed; otherwise the browser controller opens with a "Get the app" banner.
- **Consequences:** Needs a domain with association files; implements the "always recommend the app" rule without blocking anyone.

## D-010 — Gesture processing on the phone
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:** stream raw sensor data to the host / **process on the phone, send semantic events**.
- **Recommendation:** On-device input modules (calibrate → normalize → detect) send compact events such as `swing {power, angle}`; continuous inputs (tilt) are throttled to ~30 Hz and smoothed by the host.
- **Consequences:** Lower bandwidth and latency sensitivity; input modules are unit-testable; same interface for browser and native sensor sources.

## D-011 — Server-driven controller layouts
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:** controller UI per game shipped in the controller / **host tells controller which layout to show from a shared library**.
- **Recommendation:** Shared layout library (`steering`, `swing`, `buttons`, `menu`, …) selected and configured by the host per game phase.
- **Consequences:** Most new games need no controller release; a new layout type needs a controller update (instant in browser, app update or live update in the app).

## D-012 — Identity and reconnection
- **Date:** 2026-12-05 · **Status:** Proposed
- **Options:** accounts from day one / **anonymous players with reconnect tokens**.
- **Recommendation:** No accounts in MVP: nickname + colour + avatar. A reconnect token stored on the device; seats are held for 60 s while the game pauses or idles the player.
- **Consequences:** Fastest join. Accounts arrive later with purchases and stats.
