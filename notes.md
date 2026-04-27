# PR Walkthrough — VSCode Extension Idea

**Concept:** A VSCode extension that takes a PR or local diff and produces a narrative walkthrough in plain English — explaining what changed, why it matters, and translating complex logic into pseudocode. Not a code reviewer. A _teacher_.

---

## What Already Exists

| Tool                           | What it does                                               | Gap                                            |
| ------------------------------ | ---------------------------------------------------------- | ---------------------------------------------- |
| **CodeRabbit**                 | Auto-generates PR summaries + inline comments, 40+ linters | Web/GitHub UI only, not VSCode-native          |
| **Qodo (CodiumAI PR-Agent)**   | PR review + test suggestions, cross-repo context           | $30/dev/mo, focused on review not explanation  |
| **GitHub Copilot Code Review** | Inline comments + fix suggestions in GitHub UI             | Not a walkthrough; no pseudocode; web only     |
| **GitLens AI (Pro)**           | Branch walkthrough, commit explanations, PR descriptions   | Vague summaries, no file-by-file navigation UX |
| **Greptile**                   | Indexes full repo for deep cross-file context              | API service, not a walkthrough UX              |

**The gap:** No VSCode extension with a dedicated _narrative walkthrough_ panel — interactive, file-by-file, with plain English + pseudocode for logic-heavy changes. Most tools are optimizing for code review comments, not explanation.

---

## The Differentiator

Existing tools ask: _"Is this code correct/safe?"_
This tool asks: _"What did this person do and why?"_

Key angles:

- **Narrative over nitpicks** — explain the intent and flow, not just flag issues
- **Pseudocode translation** — for complex logic hunks, restate as readable pseudocode alongside the diff
- **VSCode-native** — lives in your editor sidebar, not a browser tab; no context switching
- **Local-first** — works on any `git diff`, not just GitHub PRs; no account needed
- **BYOK** — bring your own Claude/OpenAI API key; no subscription to the extension itself

Primary use cases:

- Onboarding to an unfamiliar codebase — understand a PR without knowing the whole system
- Reviewing a junior dev's PR — quickly understand their approach before diving into code
- Async understanding — "what did we actually ship last sprint" walkthrough

---

## Tech Approach

### Stack

- **TypeScript** — standard for VSCode extensions
- **VSCode Extension API** — sidebar WebviewPanel, commands, Git integration
- **`vscode.git` extension API** — access diffs from local branches; no GitHub needed for local mode
- **GitHub REST API (Octokit)** — optional: fetch PR metadata, description, linked issues
- **Anthropic Claude API** — explanation generation (or configurable: OpenAI, local Ollama)

### Architecture

```
[Command / PR URL / diff view]
        ↓
  Git diff extractor
  (vscode.git or GitHub API)
        ↓
  Prompt builder
  (diff chunks + file context + PR metadata)
        ↓
  Claude API (streaming)
        ↓
  WebviewPanel sidebar
  (file list → narrative → pseudocode blocks)
```

### Two modes

1. **GitHub PR mode** — paste a PR URL or pick from recent PRs; fetches diff + title + description via GitHub API
2. **Local diff mode** — runs on current branch vs. main/target; no GitHub account needed

---

## MVP Feature Set

### Core

- [ ] Command palette: `PR Walkthrough: Explain PR` (prompts for GitHub URL)
- [ ] Command palette: `PR Walkthrough: Explain Current Branch Diff`
- [ ] Sidebar WebviewPanel opens with:
  - High-level summary (2–4 sentences, plain English)
  - Files changed list with one-liner per file
  - Click to expand: full explanation of what changed in that file
  - Pseudocode block for logic-heavy functions
- [ ] "Jump to file" — clicking a file focuses the editor on that file
- [ ] Prev/Next file navigation buttons
- [ ] API key config in VSCode settings (`pr-walkthrough.apiKey`, `pr-walkthrough.model`)

### Nice-to-have (post-MVP)

- Streaming output (text appears as Claude generates it)
- "Explain this hunk" right-click in diff view
- Save walkthrough as markdown (commit to repo or export)
- Toggle: plain English / pseudocode / both
- Configurable depth: "one-liner per file" vs "deep dive per function"
- Support for GitLab / Bitbucket PR URLs

---

## Prompt Design

The quality of the output lives here. Rough structure:

```
You are explaining a pull request to a developer who is new to this codebase.
Do NOT comment on code quality or suggest improvements.
Your job is to explain WHAT changed and WHY, based on the diff and PR description.

PR title: {title}
PR description: {description}
Files changed: {file list}

For each file, provide:
1. One sentence: what this file does and what changed
2. If the changes include logic (not just config/style): restate the core logic in pseudocode

Diff:
{diff content}
```

Key prompt constraints:

- Suppress review instincts — Claude will want to flag issues; explicitly tell it not to
- Pseudocode only for logic changes, not for CSS/config/imports
- Chunk large PRs by file to stay within context limits

---

## Effort Estimate

| Phase                                             | Work                                  | Est. Time      |
| ------------------------------------------------- | ------------------------------------- | -------------- |
| VSCode extension scaffold (hello world + webview) | Boilerplate, package.json, activation | 2–3 hrs        |
| GitHub API integration (fetch PR diff)            | Octokit, auth, diff parsing           | 3–4 hrs        |
| Local git diff mode                               | `vscode.git` API, branch picker       | 2–3 hrs        |
| Claude API integration + prompt                   | Streaming response, chunking          | 3–4 hrs        |
| Sidebar UI (file list + walkthrough panel)        | HTML/CSS in WebviewPanel              | 4–6 hrs        |
| Settings (API key, model, depth)                  | VSCode contributes config             | 1–2 hrs        |
| **MVP total**                                     |                                       | **~15–22 hrs** |

Publishing to VSCode Marketplace: straightforward with `vsce package` + Marketplace account.

---

## Related

- [[Areas/Coding/AI Dev Frameworks/]] — BMAD, Spec Kit, GSD for building this with a spec-first approach
- [[Areas/+PlantPilot/+Roadmap]] — PlantPilot could use this during code review
- [[Areas/Coding/Claude Potential Projects.md]]

---

## Decisions

- **Distribution:** Open source, BYOK. User supplies their own Claude/OpenAI API key in VSCode settings. No backend, no auth, no subscription. Zero infra to run.
- **Monetization:** None. Ship it as a free VSCode Marketplace extension. Value is in utility + portfolio signal.

## Open Questions

- Differentiation from GitLens Pro — pseudocode + narrative angle is the hook; lean into it hard in the README
- Name ideas: **DiffNarrator**, **PRReader**, **Walkthrough**, **Unpack**
- Start with Claude API only, add OpenAI as a config option later?

## Next Steps

1. Scaffold VSCode extension: `yo code` → TypeScript → WebviewPanel boilerplate
2. Wire up `vscode.git` to get current branch diff against main
3. Call Claude API with diff, stream response into sidebar
4. Add GitHub PR URL mode (Octokit fetch + diff parse)
5. Polish UI: file list, prev/next, jump-to-file
6. Write README with BYOK setup instructions
7. Publish to VSCode Marketplace (`vsce package && vsce publish`)
