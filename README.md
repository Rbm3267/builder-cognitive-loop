# Builder Cognitive Loop

A 6-step build loop and 4 quality gates for working with an AI coding assistant. It is model-agnostic and designed to work with any coding agent (Claude Code, Google Antigravity, Gemini CLI, Cursor, Windsurf, Aider, GitHub Copilot, or custom LLM harness).

**Why it exists.** AI makes code cheap to write. What stays hard is knowing what to build, reviewing every diff, and trusting what you ship. The loop puts the effort there.

## Installation & Setup

Because the loop is defined in universal Markdown (`SKILL.md`), you can install it into any agent:

### Claude Code

**As a Claude Plugin:**
```bash
claude plugin marketplace add Rbm3267/builder-cognitive-loop
claude plugin install builder-cognitive-loop@builder-cognitive-loop
```

**As a local skill:**
```bash
mkdir -p ~/.claude/skills/builder-cognitive-loop
cp SKILL.md ~/.claude/skills/builder-cognitive-loop/SKILL.md
```

### Google Antigravity & Gemini CLI

```bash
mkdir -p ~/.gemini/config/skills/builder-cognitive-loop
cp SKILL.md ~/.gemini/config/skills/builder-cognitive-loop/SKILL.md
```

### Cursor & Windsurf

Copy `SKILL.md` into your project rules directory:
```bash
mkdir -p .cursor/rules
cp SKILL.md .cursor/rules/builder-cognitive-loop.md
```
*(Or append the contents of `SKILL.md` to `.cursorrules` / `.windsurfrules`)*

### Aider & Other CLI Agents

Pass the skill file as reference context:
```bash
aider --read SKILL.md
```

---

## The loop in one view

1. Start from a real friction and pair it with a mental model from outside your field.
2. Build the interface first. It becomes the data contract.
3. Steer with one variable per prompt.
4. Pass every diff through four gates: reject generic UI, prevent silent failures, anchor to the host's standard model, keep tooling out of tracked state.
5. Verify locally, in a real browser, and in development before production.
6. Write each gotcha into `MEMORY.md` the same session.

Full text: [SKILL.md](./SKILL.md).

## Worked example: Sola AIR

[Sola AIR](https://github.com/Rbm3267/sola-air) is a small reactive framework and compiler (about 7.5 kB gzipped core). It was built with this loop over four weeks (first commit on 2026-08-27). By 2026-11-13 it had 13 npm packages, a VS Code extension, a Chrome extension, and 137 pull requests. Every item below can be checked in the repo history or CHANGELOG.

| Step | What happened on Sola AIR | Where to check |
|---|---|---|
| 1. Friction + outside model | Friction: wanting full control of the UI and portals in hosted enterprise pages. Outside model: fine-grained reactivity from modern UI frameworks. Result: a compiler that turns `.sola` files into plain DOM calls driven by signals, with no virtual DOM. | README, `packages/compiler`, `packages/core` |
| 2. Interface first | A self-service portal page was redesigned twice before any data work stuck. Both rounds were rejected on visual grounds ("extremely basic", "coloring way off"). The second round changed the content model, not just the colors: personal requests and search, not operations dashboards. | CHANGELOG, component library |
| 3. One-variable steering | No public record. Prompts were not kept. | none |
| 4. Gates | **Gate 1:** a homepage honesty pass replaced "56 components" with the real count and "3.2 kB" with a measured size; the PR history shows icon and tile fixes in small single-purpose PRs (#125 to #127). **Gate 2:** a nested conditional block silently desynced the DOM; a bare effect statement threw a `ReferenceError`; a raw object rendered as `[object Object]`. Each was fixed and documented. **Gate 4:** CI fails on key-shaped strings (`scripts/secret-guard.mjs`) and on committed local tooling config. | `.github/workflows/ci.yml`, CHANGELOG |
| 5. Verification | Real-browser runs found bugs that simulations missed: a host page's global CSS class put a backdrop above a modal and silently blocked every click on it, confirmed by checking which element sat at the button's pixel coordinates; the host's delivery pipeline stripped `${...}` from a compiled template string. A publish dry run caught a missing `dist/` folder before release. | `e2e/`, CHANGELOG |
| 6. Compounding | `AGENTS.md` is the spec for AI coding tools. A test checks each claim in it against the compiler and core, so the notes cannot drift from the code. | `AGENTS.md` |

### A miss, for balance

After the SvelteKit 3 upgrade (PR #133), every AI feature on the live site went offline. The server key was never declared in the environment module, so the build passed and nothing failed until the deployed site was used (fixed in PR #135). The fix added a CI test that checks the server can see the key. This is the loop working as a ratchet, not as a guarantee: the gate that would have caught it did not exist until the failure happened.

## What this does not claim

- It has not been tested by anyone other than its author.
- There is no controlled before/after comparison against a default workflow.
- The timing in `SKILL.md` is a rough guide from the author's own sessions, not a measured result.

If you try it, issues with a short note on what it caught or missed are the most useful feedback.

## Privacy

This skill collects no data, transmits no telemetry, and requires no credentials. It operates entirely locally within your coding assistant session.

## Author

XD Labs. MIT license.
