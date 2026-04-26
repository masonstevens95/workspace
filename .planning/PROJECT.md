# PRReader

## What This Is

PRReader is a VS Code extension that turns a pull request or local git diff into a narrative walkthrough — plain-English explanation of what changed and why, with pseudocode translation for logic-heavy hunks. It's a teacher, not a code reviewer: built for developers onboarding to unfamiliar code, reviewing junior PRs, or catching up on what shipped last sprint.

## Core Value

When a developer opens a PR they don't fully understand, PRReader explains it to them inside their editor — file by file, in plain English — without ever switching to a browser tab.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] User can run "Explain Current Branch Diff" against the local working branch vs. its target branch (no GitHub auth required)
- [ ] Walkthrough renders in a VS Code sidebar webview: high-level summary → file list with one-liners → expandable per-file narrative
- [ ] Logic-heavy changes are restated as pseudocode alongside the diff explanation
- [ ] User can click a file in the walkthrough to focus that file in the editor; prev/next navigation between files
- [ ] Walkthrough output streams token-by-token as Claude generates it
- [ ] Right-click "Explain this hunk" in the diff view to drill into a single hunk
- [ ] User can save the walkthrough as a markdown file
- [ ] Graph/bubble view of the change with three toggleable lenses: (a) files → symbols → references, (b) call graph of changed code, (c) LLM-derived concept clusters
- [ ] User configures Anthropic API key and model in VS Code settings; defaults to Claude Sonnet 4.6
- [ ] Distributed via the VS Code Marketplace as a free, open-source, BYOK extension

### Out of Scope

- **Code review / quality comments** — explicitly suppressed; existing tools (CodeRabbit, Copilot Code Review, Qodo) own that lane. PRReader's hook is explanation, not critique.
- **Backend, accounts, or subscription** — BYOK only. No infra to run, no auth to manage, no monetization.
- **OpenAI / multi-provider support** — Anthropic-only for v1 and v2. Cuts prompt-engineering surface area in half; revisit only if a credible reason surfaces.
- **Configurable verbosity (one-liner vs deep dive)** — one good default, not a knob. Avoids tuning paralysis on the prompt.
- **Comment posting back to GitHub** — PRReader is read-only. Walkthroughs stay in the editor (or get exported as markdown).

### Deferred to v2

- GitHub PR URL mode (paste a URL, fetch via Octokit) — was originally co-equal with local diff; deferred to keep v1 small
- GitLab / Bitbucket PR URL support — follows GitHub mode

## Context

- **Author:** Mason Stevens (mason.c.stevens@gmail.com); solo project, OSS, portfolio + utility motivation.
- **Idea origin:** `/workspace/notes.md` — a fully-formed concept doc with competitive landscape (CodeRabbit, Qodo, Copilot Code Review, GitLens AI, Greptile), differentiation thesis, MVP feature set, and a rough prompt design.
- **Differentiation thesis:** Existing tools answer *"is this code correct/safe?"* PRReader answers *"what did this person do and why?"* — narrative over nitpicks, with pseudocode as the signature feature.
- **Distribution:** Open source, BYOK. User supplies their own Claude API key. Zero infra to operate, zero subscription friction.
- **Workspace layout:** Dev container at `/workspace`. Extension source lives in `pr-reader-extension/` (sub-repo with its own `.git`). `/workspace/.planning/` holds GSD planning artifacts and is local-only (not committed to the extension repo).
- **Effort estimate from idea doc:** ~15–22 hrs for the original MVP. The graph view (newly added) and streaming UI will materially expand that — likely a phase of its own.

## Constraints

- **Tech stack:** TypeScript on VS Code Extension API. Uses the built-in `vscode.git` extension for local diff access and `vscode.executeReferenceProvider` / `executeDefinitionProvider` for cross-references (language-agnostic via installed LSPs). Anthropic TypeScript SDK for Claude calls.
- **Editor target:** VS Code (and VS Code-API-compatible forks like Cursor, by virtue of the same API surface). No JetBrains, no web-only deployment.
- **Distribution:** Must publish cleanly via `vsce package` / `vsce publish` to the VS Code Marketplace. Implies clean `package.json` contributes section, marketplace-acceptable README and icon, MIT license.
- **Privacy:** Diff content goes to the user's own Claude API key — no proxying through third-party infra. Document this in the README so privacy-sensitive users understand the data flow.
- **Cost:** BYOK means the user pays Anthropic. Default to Sonnet 4.6 for quality/cost balance; surface model selection in settings so users can drop to Haiku 4.5 if they want.
- **No backend:** Hard constraint. If a feature requires a server, it's out of scope (e.g., shared walkthrough caching across users would need infra → out).

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Name: **PRReader** | Matches existing sub-repo (`pr-reader-extension/`) and is plainly searchable on the marketplace. Beat DiffNarrator (more descriptive but clunky), Walkthrough (too generic), Unpack (too cute). | — Pending |
| **Local diff first**, GitHub PR URL deferred to v2 | Fastest path to a working demo: no auth, no Octokit, no rate limits. `vscode.git` ships with VS Code. | — Pending |
| **Claude Sonnet 4.6** as default model | Best balance of narrative + pseudocode quality vs. token cost. Haiku 4.5 risks weak pseudocode on dense logic; Opus 4.7 is too expensive for default BYOK. | — Pending |
| **Anthropic-only**, no OpenAI provider option even in v2 | Halves prompt-engineering surface area. Provider-portability is a non-goal; pseudocode quality is the goal. | — Pending |
| **Graph view ships all three lenses toggleable** (file/symbol/reference, call graph, concept clusters) | User picked the most flexible shape. Likely warrants its own phase given AST/LSP work + viz library + LLM-derived clustering pipeline. | — Pending |
| **Streaming output in v1 MVP** | Big perceived-latency win; standard expectation in 2026 for any LLM-driven UI. Webview ↔ extension message-passing complexity is acceptable. | — Pending |
| **Extension code lives in `pr-reader-extension/`** sub-repo | Keeps planning docs (`.planning/`) separate from publishable source. Sub-repo has its own `.git`, `LICENSE`, `README.md`. | — Pending |
| **No code-review / quality commentary** | Explicit prompt suppression. The market has reviewers; it lacks teachers. Conflating the two would dilute the differentiator. | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-26 after initialization*
