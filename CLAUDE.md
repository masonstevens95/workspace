<!-- GSD:project-start source:PROJECT.md -->
## Project

**PRReader**

PRReader is a VS Code extension that turns a pull request or local git diff into a narrative walkthrough — plain-English explanation of what changed and why, with pseudocode translation for logic-heavy hunks. It's a teacher, not a code reviewer: built for developers onboarding to unfamiliar code, reviewing junior PRs, or catching up on what shipped last sprint.

**Core Value:** When a developer opens a PR they don't fully understand, PRReader explains it to them inside their editor — file by file, in plain English — without ever switching to a browser tab.

### Constraints

- **Tech stack:** TypeScript on VS Code Extension API. Uses the built-in `vscode.git` extension for local diff access and `vscode.executeReferenceProvider` / `executeDefinitionProvider` for cross-references (language-agnostic via installed LSPs). Anthropic TypeScript SDK for Claude calls.
- **Editor target:** VS Code (and VS Code-API-compatible forks like Cursor, by virtue of the same API surface). No JetBrains, no web-only deployment.
- **Distribution:** Must publish cleanly via `vsce package` / `vsce publish` to the VS Code Marketplace. Implies clean `package.json` contributes section, marketplace-acceptable README and icon, MIT license.
- **Privacy:** Diff content goes to the user's own Claude API key — no proxying through third-party infra. Document this in the README so privacy-sensitive users understand the data flow.
- **Cost:** BYOK means the user pays Anthropic. Default to Sonnet 4.6 for quality/cost balance; surface model selection in settings so users can drop to Haiku 4.5 if they want.
- **No backend:** Hard constraint. If a feature requires a server, it's out of scope (e.g., shared walkthrough caching across users would need infra → out).
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Recommended Stack
### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| TypeScript | ^5.7 | Source language | Standard for VS Code extensions; first-class types via `@types/vscode` |
| Node.js | 20.x | Extension host runtime | Matches VS Code 1.95+ Electron runtime; LTS through 2026 |
| `@types/vscode` | ^1.95.0 | VS Code API types | Pin to the lowest version you actually use (sets `engines.vscode` floor in `package.json`) |
| `@vscode/vsce` | ^3.x | Package & publish CLI | Renamed from `vsce`; `npx @vscode/vsce package` / `publish` are the canonical commands |
| `@anthropic-ai/sdk` | ^0.40+ | Claude API client | Official TS SDK; native streaming via async iterators (`for await` on `messages.stream()`) |
| esbuild | ^0.24 | Bundler | VS Code team's current default; ~100x faster than webpack; produces small CJS bundle for extension host + IIFE for webview |
### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Cytoscape.js | ^3.30 | Graph rendering for the bubble view | Best fit for VS Code webview: small core (~120KB gz), CSP-friendly, no dependencies on global window state, supports force-directed + hierarchical layouts |
| `cytoscape-fcose` | ^2.x | Force-directed layout extension | Better than the built-in `cose` layout for call-graph-style data |
| `cytoscape-dagre` | ^2.x | Hierarchical layout extension | For the file → symbol → reference tree lens |
| `parse-diff` | ^0.11 | Unified diff parser | Lightweight, no deps; for splitting `vscode.git` diff output into per-file/per-hunk structures |
| `marked` | ^14.x | Markdown → HTML in webview | Sanitize with DOMPurify; smaller than markdown-it; CSP-compatible |
| `dompurify` | ^3.x | HTML sanitizer | Required if rendering LLM output as markdown in a webview |
| `highlight.js` | ^11.x | Syntax highlighting in pseudocode/code blocks | CSP-compatible (no eval); smaller than Shiki for our needs |
### Development Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| `@vscode/test-electron` | E2E test runner that spins up an Electron VS Code instance | Required for any test that touches the `vscode` API surface |
| `@vscode/test-cli` | Wrapper that drives `@vscode/test-electron` from `package.json` scripts | Newer (2024+); use this over hand-rolled `runTests.ts` boilerplate |
| `vitest` | Unit test runner | Faster than jest; ESM-native; use for pure-function tests (diff parsing, prompt builder) |
| `eslint` ^9 + `@typescript-eslint` | Lint | Flat config (`eslint.config.js`); pin TS-ESLint to a version compatible with TS 5.7 |
| `prettier` ^3 | Format | Run via lint-staged on commit |
| `npm` | Package manager | Use npm (not pnpm) — VS Code's tooling and `vsce` assume npm-style `node_modules`; pnpm's symlinked structure has caused publishing issues |
## Installation
# Core (production)
# Dev dependencies
## Alternatives Considered
| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| esbuild | webpack | If you need code-splitting in the webview bundle (we don't — single-page webview) |
| esbuild | Rollup | If publishing a library; not relevant for an extension |
| Cytoscape.js | react-flow | If the team is React-heavy and wants a richer node-component model — but pulls in React (~140KB gz) and doesn't ship its own layout algos |
| Cytoscape.js | D3 | If the visualization is bespoke beyond graph layouts; D3 is lower-level and forces you to reinvent layout |
| Cytoscape.js | vis.js Network | If you need physics simulation specifically; less actively maintained than Cytoscape |
| `marked` | markdown-it | If you need extensive plugin support (footnotes, etc.); we don't |
| vitest | jest | If team has heavy jest investment; vitest is simpler to wire into ESM + esbuild |
| `parse-diff` | `diff2html` | If you want a pre-built diff renderer; we want raw diff structure to feed the LLM, not render it |
## What NOT to Use
| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `vscode` package as a runtime dep | It's a peer/types-only package; bundling causes activation crashes | `@types/vscode` only (devDep), no runtime import |
| Webpack with extension host code | Slow rebuilds; complex config; team has moved to esbuild | esbuild |
| React in the webview (default) | Bundle bloat (~140KB gz min) for a UI that's mostly a list + a graph | Vanilla TS + lit-html if you want templating, or Preact (~3KB gz) if you must have a component model |
| `node-fetch` | VS Code extension host has global `fetch` (Node 18+); adds bundle size for nothing | Native `fetch` |
| Loading external scripts in webview via `<script src="https://…">` | Blocked by CSP; will silently fail | Bundle into webview asset and load via `webview.asWebviewUri(localResourceRoot)` |
| `child_process` for git | Extension host already has `vscode.git` extension API which handles auth, hooks, working tree state | `vscode.extensions.getExtension('vscode.git').exports.getAPI(1)` |
| Global API key in `package.json` settings | Settings are world-readable, sync to user's Settings Sync, end up in screenshots | `context.secrets` (SecretStorage API) |
## Stack Patterns by Variant
- Use `@types/vscode` ^1.95 and set `engines.vscode: "^1.95.0"`
- Use built-in `vscode.git` extension API
- Skip any cross-editor abstraction layer
- They share VS Code's extension API surface — `package.json` extension is portable as-is
- Test in a Cursor instance before claiming compatibility in marketplace listing
- Avoid VS Code-only APIs if you can (check API docs for "Proposed" APIs — these are unlikely to exist in forks)
- `vscode.executeReferenceProvider` returns empty — graph "files → symbols → references" lens shows the file-only level
- Surface this gracefully in the UI: "No language server detected; install [language] extension to see references"
## Version Compatibility
| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `@types/vscode` ^1.95 | VS Code 1.95+ | This is the floor in `engines.vscode`; users on older VS Code can't install |
| `@anthropic-ai/sdk` ^0.40+ | Node 20+ | SDK uses native fetch / streams; older Node will fail at runtime |
| `cytoscape` ^3.30 | Browser (webview) only | Don't import from extension host — uses `window` |
| esbuild ^0.24 | Node 20+ | Output `format: 'cjs'` for extension host (`main`), `format: 'iife'` for webview |
## Sources
- VS Code Extension API docs (`code.visualstudio.com/api`) — verified webview, settings, secrets, git API patterns
- `@vscode/vsce` README — packaging command set
- Anthropic TypeScript SDK README — streaming patterns, model IDs (`claude-sonnet-4-6` is the current ID)
- Cytoscape.js docs — confirmed 3.30 still supports CSP-restricted environments
- Training data through Jan 2026 — versions to verify against npm registry at install time
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
