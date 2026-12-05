# CLAUDE.md

Guidance for AI assistants working in this repository.

## Read first
1. `docs/PLANNING_BRIEF.md` — the product, confirmed requirements, collaboration rules.
2. `docs/DECISION_LOG.md` — what is Accepted vs Proposed. Never treat a Proposed decision as final.

## Current phase
**Planning.** Do not write implementation code, scaffold projects or install dependencies until the team
explicitly approves the architecture and starts development.

## Rules
- Explain alternatives, trade-offs and a recommendation before any major product or technical decision.
- Record every decision in `docs/DECISION_LOG.md` (ID, date, status, options, decision, consequences). Never delete entries; mark them `Superseded`.
- Label information as **Confirmed**, **Assumption** or **Open question**.
- Ask questions in small groups (3–5).
- Grow the docs only as decisions are finalized; no speculative filler.
- Verify technical claims against current official documentation or a spike; store spike results in `docs/research/`.
- Prefer simple, maintainable solutions. Rule of two: extract frameworks only after two real games need them.
- This is a proprietary, commercial project: do not add open-source licenses.
- Never add AI co-author or attribution lines (e.g. `Co-Authored-By: Claude`) to commits or pull requests.
- Follow the workflow and definition of done in `CONTRIBUTING.md`; requirements live in `docs/PRD.md`.
