# Working on PocketParty

How the two of us plan, build, review and finish work.

## From story to merged code

1. **Issue** — every user story in [`docs/PRD.md`](docs/PRD.md) becomes a GitHub issue titled with its ID, e.g. `US-12 Enable motion on iPhone`. Paste the acceptance criteria into the issue as a checklist. Bugs and small tasks get their own issues.
2. **Board** — issues live on the GitHub Projects board: *Backlog → Ready → In progress → In review → Done*. Milestones match the roadmap phases (`Phase 0`, `Phase 1`, …).
3. **Branch** — one branch per issue: `feature/US-12-motion-permission`, `fix/123-reconnect-crash`. Never commit directly to `main`.
4. **Pull request** — open a PR that links the issue (`Closes #12`). Add screenshots or a short video for anything visible.
5. **Review** — the **other person** reviews and approves. Ask questions in the review; explaining your code is part of learning.
6. **Merge** — squash-merge into `main` once the definition of done is met.

## Definition of Ready (before starting a story)

- [ ] The story has clear acceptance criteria.
- [ ] Open design questions are answered (or the story is a spike).
- [ ] It fits in about a week; otherwise split it.

## Definition of Done (before merging)

- [ ] **All acceptance criteria** in the issue are checked off.
- [ ] **Reviewed and approved** by the other person in the pull request.
- [ ] **Tested on real phones** if it touches the controller, sensors or joining: at least one iPhone and one Android phone. Host-only changes may be tested with the virtual controllers (US-40).
- [ ] **Automated checks pass**: type check, lint and tests in CI.
- [ ] **Tests added** for logic: gesture detection, scoring, room and reconnection rules.
- [ ] **No hard-coded UI text** (translation files) and no secrets in the code.
- [ ] **Docs updated**: `DECISION_LOG.md` if a decision was made or changed, `PRD.md` if requirements changed.
- [ ] **No regressions** in the NFR targets this change touches (latency, frame rate, load size).

## Commit messages

Short, imperative and specific: `Add iOS motion permission screen`, `Fix seat not restored after reconnect`.
Reference the issue in the PR, not necessarily in every commit. No AI co-author or attribution lines.
