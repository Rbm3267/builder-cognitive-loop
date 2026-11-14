---
name: builder-cognitive-loop
description: Use when starting a new feature or prototype, redesigning a UI, steering an AI coding assistant through a build, reviewing a diff for regressions, or preparing a release. Applies a 6-step outside-in build loop and 4 quality gates, with local verification before anything ships.
---

# Builder Cognitive Loop

A build rhythm for working with an AI coding assistant. AI makes code cheap to generate, so the limits are clarity of intent, review of every diff, and trust in what ships. This loop puts effort there.

## The loop

1. **Start from a real friction, paired with an outside model.**
   State the actual problem you hit in your own work. Then pick one working mental model from a different field and use it as a design lens (for example: fine-grained reactivity from modern UI frameworks, live telemetry from motorsport, isolation between agents, precision measurement). Write both down in one short paragraph before any code.

2. **Build the interface first.**
   Make the visible artifact (layout, density, motion, states) before backend work. Treat it as the contract: whatever the interface needs becomes the data requirement. Define light and dark token baselines early so later changes stay consistent.

3. **Steer with one variable at a time.**
   One short instruction per prompt. Change one thing, check the diff, then move on. Do not combine layout, auth, data, and logic in a single request.

4. **Pass every diff through the four gates (below).**

5. **Verify locally before anything ships.**
   Run the project's unit tests, browser tests, and any drift or config checks. Test the real thing in a real browser, not a simulation. Deploy to a development environment first and wait for explicit approval before production.

6. **Write down every gotcha right away.**
   When you resolve an undocumented behavior or deployment trap, append it to the project's `MEMORY.md` (or equivalent notes file) in the same session. The next session loads it, so the same problem is not solved twice.

## The four gates

| Gate | Check | Block |
|---|---|---|
| 1. Reject generic or janky UI | Visual craft and interaction | Cramped layouts, jumpy counters, default-AI styling, hype wording, off-center or wobbling SVG |
| 2. Prevent regressions and silent failures | Runtime stability | Empty `catch` blocks, broken references, missing imports, unhandled null or empty states |
| 3. Anchor to the host's standard model | Platform integrity | Custom tables or constructs where the platform already has a standard one; hard-coded IDs |
| 4. Keep tooling out of tracked state | Operational cleanliness | Dev or observer tools writing to files or records that ship or sync; local tooling config or secrets in the repo |

## Rules of use

- If a claim in copy or docs cannot be backed by code or a measurement, remove it or relabel it as illustrative.
- When a diff fails a gate, fix that one thing and re-run the gate. Do not batch fixes.
- Do not touch production without explicit approval.
- Timing is a rough guide, not a rule: friction and model in the first minutes, interface in the first half hour, steering through the first hour or two, gates and verification before the end of the session.
