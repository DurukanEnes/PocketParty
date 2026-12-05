# PocketParty – Product Requirements (PRD)

_Status: **Draft for review** · Last updated: 2026-12-05_

This document holds the **MVP requirements**:
1. **Functional requirements** written as user stories with acceptance criteria. Each story becomes one GitHub issue.
2. **Non-functional requirements** as a table of measurable targets.

The working process (pull requests, reviews, definition of done) is in [`CONTRIBUTING.md`](../CONTRIBUTING.md).
Sections on audience, monetization and success-metric targets will be added after the next question round.

---

## How to read this

- **ID** — `US-xx` for user stories, `NFR-xx` for non-functional requirements. Use the ID in the GitHub issue title and branch name.
- **Priority** — **Must** (MVP cannot launch without it) · **Should** (expected in the MVP, can slip) · **Could** (only if there is time).
- **Phase** — the roadmap phase where it is built (see [`DEVELOPMENT_ROADMAP.md`](DEVELOPMENT_ROADMAP.md)).
- **Roles** — *Host*: the person at the shared screen. *Player*: anyone with a phone. *Leader*: the player who controls the menus. *Developer*: one of us.
- Numbers marked † are initial targets and will be confirmed in Phase 0.

---

## 1. Functional requirements (user stories)

### Epic A — Room creation and joining

**US-01 · Create a room** · Must · Phase 1
As a host, I open PocketParty on the shared screen and a room is created automatically, so I can start a party with no setup.
*Done when:*
- A room code and QR code are on screen ≤ 3 s after the page loads.
- The code has 4 letters, contains no confusable characters (O/0, I/1) and no offensive words.
- The code and QR can be read from 3 m away on a 13" laptop screen.
- No two active rooms share a code.

**US-02 · Join by scanning the QR code (browser)** · Must · Phase 1
As a player, I scan the QR code with my phone camera and land in the lobby, with no install or account.
*Done when:*
- Scanning opens the browser controller with the room code already filled in.
- A first-time iPhone Safari user is in the lobby in **≤ 30 s** (median, measured in playtests), including the motion permission step.
- The same flow works in Android Chrome.

**US-03 · Join by typing the room code** · Must · Phase 1
As a player whose camera cannot scan, I type the room code on the website and join.
*Done when:*
- Codes are accepted in upper or lower case.
- A wrong code shows "Room not found" within 1 s.
- A full room shows "This room is full (4/4)".

**US-04 · Open the app when it is installed** · Should · Phase 6
As a player who has the PocketParty app, scanning the QR opens the app directly in the room.
*Done when:*
- On iOS and Android, the QR link opens the installed app straight into the room.
- Without the app, the same link opens the browser controller.

**US-05 · Recommend the app** · Should · Phase 6
As a browser player, I see a short, dismissible suggestion to get the app.
*Done when:*
- The banner names the benefits (vibration, smoother controls).
- It never blocks joining or playing.
- After it is dismissed, it does not come back in the same session.

**US-06 · Room capacity** · Must · Phase 1
As a host, I want the room to hold at most 4 players, so the game stays playable.
*Done when:*
- A 5th player cannot join and sees a "Room full" message.
- A seat frees up when a player leaves (see US-31 for disconnects).

### Epic B — Player identity and lobby

**US-07 · Choose a nickname and colour** · Must · Phase 1
As a player, I enter a nickname and get a colour, so everyone can tell who is who.
*Done when:*
- The nickname is 1–12 characters and is required.
- Each player gets a different colour from a colour-blind-safe palette and can switch to any free colour.
- Changes appear on the shared screen within 0.5 s.

**US-08 · See who is in the lobby** · Must · Phase 1
As a host, I see every joined player in the lobby, so I know when everyone is ready.
*Done when:*
- The lobby shows each player's name, colour and connection status.
- Each join plays a short animation and sound.
- The room code and QR stay visible while the lobby has free seats.

**US-09 · Party leader** · Must · Phase 1
As the first player to join, I become the leader and control the menus from my phone, so nobody has to touch the laptop.
*Done when:*
- The leader is marked (e.g. a crown) on the shared screen and on their phone.
- If the leader leaves, the player who joined next becomes leader within 2 s.

**US-10 · Remember my nickname** · Should · Phase 1
As a returning player, my phone remembers my last nickname and colour.
*Done when:* the join screen is pre-filled on the next visit, in both browser and app.

**US-11 · Remove a player** · Could · Phase 4
As a leader, I can remove a player from the lobby (e.g. someone who joined by mistake).
*Done when:* the removed player's phone shows "You were removed from the room" and the seat frees up.

### Epic C — Controller and motion

**US-12 · Enable motion on iPhone** · Must · Phase 1
As an iPhone browser player, I am asked once, clearly, to allow motion access.
*Done when:*
- A screen explains why motion is needed and has one "Enable motion" button.
- If permission is denied, the player sees how to re-enable it and is offered assist mode (US-35).
- Android players skip this screen.

**US-13 · Calibrate before a motion game** · Must · Phase 2
As a player, I hold my phone in the game's starting position and tap once to calibrate.
*Done when:*
- Calibration takes ≤ 5 s and is explained with one picture.
- The calibration is kept for the rest of the session for that game and can be redone at any time.

**US-14 · The controller adapts to the game** · Must · Phase 1
As a player, my phone automatically shows the right controls for what is happening on the shared screen.
*Done when:*
- The controller switches layout ≤ 0.5 s after the game phase changes (lobby, menu, game, results).
- The player never has to navigate menus on the phone during a game.

**US-15 · Keep the phone screen awake** · Must · Phase 1
As a player, my phone screen does not dim or lock while I am in a room.
*Done when:* the screen stays on for a 30-minute session on iPhone and Android, in browser and app.

**US-16 · Feedback on my phone** · Should · Phase 2
As a player, my phone shows my name and colour and tells me what is happening ("Your turn!", "2nd place").
*Done when:*
- Every layout shows the player's colour and name.
- Key events (my turn, hit, finish) trigger a vibration in the app and on Android browsers.

**US-17 · Correct phone orientation** · Must · Phase 2
As a player, I am told how to hold my phone for each game.
*Done when:*
- Each game declares portrait or landscape.
- If the phone is held the wrong way, a rotate prompt appears and the controls are hidden.

### Epic D — Party flow

**US-18 · Pick a game from my phone** · Must · Phase 4
As a leader, I browse and start games from my phone while the shared screen follows along.
*Done when:*
- Each game has an icon, a name and a one-line description.
- The shared screen mirrors the leader's highlighted choice.
- A game can only be started with ≥ 2 players.

**US-19 · Quick tutorial** · Must · Phase 4
As a new player, I learn how to play in seconds, before the game starts.
*Done when:*
- Each game opens with an animated how-to of ≤ 10 s on the shared screen, plus a matching hint on each phone.
- The leader can skip it.

**US-20 · Consistent game flow** · Must · Phase 4
As a player, every game starts and ends the same way, so the party feels smooth.
*Done when:* every game goes through *waiting → countdown (3-2-1) → playing → finished*, with the same visual and sound cues.

**US-21 · Results after each game** · Must · Phase 2
As a player, I see who won and a fun highlight after each game.
*Done when:*
- Placements and points earned are shown.
- The results screen lasts ≤ 15 s, or until the leader continues.
- Each phone shows that player's own result.

**US-22 · Party scoreboard** · Should · Phase 4
As a group, we see total points across games and celebrate an overall winner.
*Done when:*
- The leader picks a party length (3 or 5 games) or open-ended play.
- Total points are shown between games.
- A winner celebration plays at the end of the party.

**US-23 · Rematch** · Must · Phase 2
As a leader, I can replay the same game with one tap.
*Done when:* "Play again" on the results screen restarts the game with the same players.

**US-24 · Join between games** · Should · Phase 4
As a late player, I can join while a party is running and play from the next game.
*Done when:*
- Joining mid-game puts the player in a "you'll join the next game" state.
- They start the party scoreboard with 0 points.

### Epic E — Game #1: Tilt Racing

**US-25 · Steer by tilting** · Must · Phase 2
As a player, I steer my car by tilting my phone like a steering wheel.
*Done when:*
- The car reacts to tilt within the latency target (NFR-01).
- There is a small dead zone around the centre.
- Full steering is reached at about 45° of tilt†.
- Steering feels the same on every test phone after calibration.

**US-26 · Accelerate and brake** · Must · Phase 2
As a player, I control speed with simple on-screen controls.
*Done when:* there is a hold-to-accelerate button and a brake button, usable with thumbs while the phone is held like a wheel. *(Auto-accelerate is to be tested in playtests.)*

**US-27 · Finish the race** · Must · Phase 2
As a player, I race a set number of laps and see my live position.
*Done when:*
- A race is 3 laps†.
- Each phone shows the player's live position.
- The finishing order feeds the results screen (US-21).

### Epic F — Game #2: Golf Swing

**US-28 · Swing to hit the ball** · Must · Phase 3
As a player, I swing my phone like a club to hit the ball.
*Done when:*
- Swing speed sets the shot power.
- The same swing gives the same power within ±10 %† on all test phones after calibration.
- A swing is only counted after the player arms it (holds a button), so accidental movement does not trigger a shot.

**US-29 · Aim before the shot** · Must · Phase 3
As a player, I aim the shot before swinging.
*Done when:* the shot direction can be set before the swing (by touch or by rotating the phone), and the aim line is shown on the shared screen.

**US-30 · Take turns** · Must · Phase 3
As a player, I know clearly when it is my turn.
*Done when:*
- The active player's phone shows "Your turn" and vibrates (app/Android).
- Other phones show whose turn it is.

### Epic G — Connection problems

**US-31 · Reconnect automatically** · Must · Phase 1
As a player whose phone locked or lost Wi-Fi, I get back into my seat without doing anything.
*Done when:*
- Within 60 s of disconnecting, reopening the same browser tab or app restores the same seat, name, colour and score, with no code entry.
- The reconnect happens ≤ 5 s after the network returns.

**US-32 · Handle a missing player during a game** · Must · Phase 2
As a group, the game carries on fairly if someone drops out.
*Done when:*
- The missing player is marked "Disconnected" on the shared screen.
- In turn-based games their turn is skipped; in real-time games their character idles.
- After 60 s their seat is released.

**US-33 · Recover when the shared screen reloads** · Should · Phase 4
As a host, if I accidentally refresh or the screen loses connection, the party is not lost.
*Done when:*
- Phones show "Waiting for the screen…".
- Within 60 s, the reloaded screen restores the room, players and party scores.
- The current game round may restart.

**US-34 · Outdated app** · Must · Phase 6
As a player with an old version of the app, I am told what to do instead of hitting a silent error.
*Done when:* an app version that is too old shows "Update the app, or continue in the browser", with both options working.

### Epic H — Accessibility and safety

**US-35 · Assist mode** · Must · Phase 5
As a player who cannot make big motions, I can play every game with touch controls.
*Done when:*
- Every motion game has a touch alternative that each player can switch on from their phone.
- Assist mode is playable to the end of every game.

**US-36 · Grip warning** · Must · Phase 2
As a player, I am reminded to hold my phone firmly before motion games.
*Done when:* before the first motion game of a session, each phone shows a short grip/wrist-strap reminder that must be confirmed with one tap.

**US-37 · Readable and colour-safe** · Must · Phase 5
As a player, I can read the shared screen from the sofa and tell players apart regardless of colour vision.
*Done when:*
- Text meets the sizes and contrast in NFR-15.
- Players are told apart by colour **and** by name or icon.

### Epic I — Settings

**US-38 · Sound settings** · Should · Phase 5
As a host, I can change music and sound-effect volume separately, or mute them.
*Done when:* the settings are on the shared screen, are remembered on that device, and apply immediately.

**US-39 · Language** · Must · Phase 5
As a player, I see PocketParty in my language (launch languages to be decided).
*Done when:*
- Every UI string comes from translation files.
- Switching language needs no code change.

### Epic J — Developer tools

**US-40 · Virtual controllers** · Must · Phase 1
As a developer, I can open up to 4 simulated controllers in desktop browser tabs and control tilt and swing with keyboard and mouse.
*Done when:* a full party (join → game → results) can be played on one computer with no phones.

**US-41 · Debug overlay** · Should · Phase 1
As a developer, I can see latency, sensor rate and connection state live.
*Done when:* a toggle in development builds shows these values on the shared screen and on each controller.

**US-42 · Analytics and crash reports** · Should · Phase 6
As the team, we learn how PocketParty is used and where it breaks, without collecting personal data.
*Done when:*
- Join time, session length, games per session, rematch rate and browser→app conversion are recorded anonymously.
- Crashes are reported with device and OS details.
- Consent is asked where the law requires it.

---

## 2. Non-functional requirements

Initial targets (†) are validated during Phase 0 and then fixed. If a target changes, record why in `DECISION_LOG.md`.

| ID | Area | Requirement | Target | How we measure |
|---|---|---|---|---|
| NFR-01 | Input latency | Phone input → visible reaction on the shared screen | median ≤ 80 ms, p95 ≤ 120 ms† | Timestamped round-trip test on home Wi-Fi and 4G; spot-check with slow-motion video |
| NFR-02 | Frame rate | Shared screen during gameplay | 60 fps, p95 frame ≥ 50 fps on reference devices† | Built-in FPS counter on a 2019+ laptop with integrated graphics and a recent base-model iPad |
| NFR-03 | Sensor rate | Motion samples on the phone | ≥ 50 Hz browser, ≥ 100 Hz app† | Debug overlay (US-41) |
| NFR-04 | Join speed | QR scan → in the lobby | First-time browser ≤ 30 s median; returning app user ≤ 10 s | Stopwatch in playtests; analytics (US-42) |
| NFR-05 | Room creation | Page open → code and QR on screen | ≤ 3 s | Analytics / manual test |
| NFR-06 | Reconnection | Seat held after disconnect; time to reconnect | Seat held 60 s; reconnect ≤ 5 s after network returns | Turn Wi-Fi off and on, lock the phone, during a game |
| NFR-07 | Controller load | Controller page on a phone | ≤ 2 s on 4G; initial JavaScript ≤ 300 KB gzipped† | Lighthouse (mobile), bundle report |
| NFR-08 | Bandwidth | Data per controller during play | ≤ 20 KB/s† | Network inspector during a race |
| NFR-09 | Battery | Controller battery use | ≤ 10 % per 30 min on a mid-range phone† | 30-minute session test |
| NFR-10 | Supported controllers | Phones we test and support | iOS Safari and Android Chrome: latest 2 major versions; PocketParty app: iOS and Android, latest 2 major OS versions | Device test matrix before each release |
| NFR-11 | Supported hosts | Shared screens we test and support | Latest Chrome, Edge, Safari, Firefox on desktop; iPad and Android tablet (app or browser) | Device test matrix before each release |
| NFR-12 | Availability | Relay server uptime | ≥ 99.5 % per month (MVP); clear message if the server can't be reached | Uptime monitor |
| NFR-13 | Capacity | Concurrent rooms per server instance | ≥ 200 rooms × 5 connections† | Load test with simulated controllers (US-40) |
| NFR-14 | Security | Traffic and room access | All traffic over HTTPS/WSS; join attempts rate-limited (≤ 10 wrong codes/min per IP); codes invalid once a room closes | Config review; automated test |
| NFR-15 | Accessibility | Visual readability | UI text contrast ≥ WCAG AA (4.5:1); min text height on the shared screen readable at 3 m; palette distinguishable under protanopia, deuteranopia and tritanopia | Contrast checker; colour-blindness simulator; sofa test |
| NFR-16 | Privacy | Personal data | Only nickname and colour; nothing stored on the server after a room closes; analytics anonymous | Data-flow review before launch |
| NFR-17 | Localization | Translatable UI | 0 hard-coded user-visible strings | Lint rule / review |
| NFR-18 | Stability | Crash-free sessions | ≥ 99 % in beta | Crash reporting (US-42) |
| NFR-19 | Maintainability | Adding a new mini-game | No server changes; no controller changes if it uses existing layouts | Checked when building game #3 |
| NFR-20 | Code quality | Every pull request | TypeScript strict mode; lint, type check and tests pass in CI | GitHub Actions |
