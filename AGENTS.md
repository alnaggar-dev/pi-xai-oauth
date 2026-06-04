# AGENTS.md — AI Agent Operations Manual for pi-xai-oauth

> **For AI coding agents only.** Keep this file machine-readable and concise. Human-facing docs live in README.md.

## Project Overview
pi-xai-oauth is a pi-package that registers the xAI OAuth provider ("xai-auth") and Grok models (including grok-4.3 with 1M context + reasoning) for the pi coding agent framework.

Core flow: `bin/setup.js` → `pi install` → provider registration in `extensions/xai-oauth.ts` → OAuth PKCE login in `extensions/xai/oauth.ts` → streaming via xAI API helpers in `extensions/xai/responses.ts`.

## Key Commands (Exact, Copy-Paste Ready)
- Install / setup: `node bin/setup.js` or `npm run setup` (if added)
- Install as pi extension: `pi install npm:pi-xai-oauth`
- Run TypeScript: `npx tsc --noEmit` (validate)
- Git: Always work on feature branches. Current branch for this work: `feature/xai-tools-all-verified`

## Architecture & Boundaries (MUST / MUST NOT)
**MUST:**
- Register providers via `pi.registerProvider("xai-auth", { ... })`
- Use PKCE OAuth flow with local callback server
- Support reasoning levels: none / low / medium / high
- Reuse `~/.grok/auth.json` when possible
- Keep models list in sync with xAI releases

**MUST NOT:**
- Hardcode API keys (use OAuth only)
- Modify core pi-coding-agent internals
- Touch unrelated extensions or skills
- Skip error handling on OAuth refresh

## File Structure & Wayfinding
```
pi-xai-oauth/
├── bin/
│   └── setup.js          # One-command installer + settings seeder
├── extensions/
│   ├── xai-oauth.ts      # Thin entrypoint: provider registration + tool orchestration
│   └── xai/              # Focused implementation modules
│       ├── constants.ts  # URLs, defaults, OAuth constants
│       ├── models.ts     # Model catalog + routing helpers
│       ├── oauth.ts      # OAuth discovery/login/refresh/callback helpers
│       ├── auth.ts       # Credential reuse + token resolution helpers
│       ├── payload.ts    # Responses payload normalization
│       ├── responses.ts  # xAI request/stream helpers
│       └── tools/        # Custom xAI tools + Cursor/Grok CLI shims
├── package.json
├── tsconfig.json
├── README.md
├── AGENTS.md             # This file
└── .scaffold/            # Persistent agent state (auto-generated on init)
    ├── plan.md
    ├── constraints.md
    ├── progress.md
    ├── context.md
    └── (custom overrides here)
```

Start any task by reading:
1. `extensions/xai-oauth.ts` (provider entrypoint)
2. Relevant `extensions/xai/` domain module for the task
3. `bin/setup.js`
4. This AGENTS.md

## Style & Quality Rules
- Use TypeScript strict mode
- Prefer async/await for OAuth and API calls
- Add JSDoc for all exported functions
- Keep OAuth callback server minimal and secure
- Never log sensitive tokens

## Safety Gates
- Before any file edit: run `git status` and confirm on correct branch
- Before committing: ensure `npx tsc --noEmit` passes
- For multi-agent work: always use the subagent tool with explicit parallel or chain mode
- External state lives in `.scaffold/` — update progress.md after every major step

## Multi-Agent Workflow (Preferred)
When complex work is needed:
1. Use `subagent` in PARALLEL mode for research + planning
2. Delegate to specialized agents (researcher, planner, reviewer, worker)
3. Save outputs to `.scaffold/` files
4. Review with `reviewer` agent before implementation

## Persistent State (Use These Files)
- `.scaffold/plan.md` — Current implementation plan with steps and owners
- `.scaffold/constraints.md` — Hard rules and boundaries
- `.scaffold/progress.md` — What has been done + next actions
- `.scaffold/context.md` — Shared context for handoff between agents

## Next Steps When Starting Fresh
1. Read this AGENTS.md + README.md
2. Run `git checkout -b feature/your-task`
3. Check `.scaffold/plan.md` for current work
4. Use parallel subagents for heavy lifting

This file should be updated whenever architecture, commands, or rules change.

# Fork Maintenance

This repo is a **personal fork**. Your customizations live on `custom/main` and must survive upstream merges. The `.fork/` toolkit and the `fork-change` / `upstream-update` / `propose-upstream` skills are how. Read `.fork/CHANGES.md` before changing code or merging upstream.

## Hard rules

- **Never edit `upstream/main`, never `git pull upstream main`** — `fetch`, inspect, then merge.
- **Register every customization** in `.fork/CHANGES.md` (one entry per feature) in the *same* `custom:` commit — the `commit-msg` hook warns (never blocks) if you forget, whether or not you used the `custom:` prefix.
- **Lowest-risk integration point wins:** upstream extension point > net-new file you own > small in-place edit > `merge=ours` whole-file override (last resort — it hides upstream changes, including security fixes).
- **`./.fork/verify.sh` is the gate** before any merge commit: it builds/tests and runs the `Verify` of *every* registry entry, proving your customizations survived. The `pre-commit` / `pre-merge-commit` hooks run `verify.sh --registry` and block the commit on failure (bypass: `git commit --no-verify`).
- **Merge small and often** (or merge upstream **release tags**), and **prune** with `./.fork/audit.sh` — the cheapest customization is one you can delete.

## Adding a customization → run the `fork-change` skill

Smallest reasonable change at the lowest-risk integration point; one `.fork/CHANGES.md` entry; `./.fork/verify.sh`; commit with a `custom:` prefix.

Forgot to register as you went? You'll usually be nudged at commit time — the `commit-msg` hook warns (never blocks) when a commit changes a registrable file without updating `.fork/CHANGES.md`. To recover, the `fork-change` skill also **backfills**: `./.fork/audit.sh` lists committed changes covered by no `Touches`/`Symbols` anchor (and `git diff`/`git status` show any still-uncommitted ones), and the skill reads each diff and writes a real entry (truthful `Reason`, runnable `Verify`) that describes what you actually built — not a rubber-stamp.

## Updating from upstream → run the `upstream-update` skill

Refuses a dirty tree. Always a paused `git merge --no-ff --no-commit`, resolve, drift-check, `verify.sh`, journal in `.fork/MERGES.md`, then commit — never silently take upstream and drop a custom behavior.

## Proposing a change upstream → run the `propose-upstream` skill

A customization you built for your fork may be worth sending to the original author. Don't build it twice: make it normally with `fork-change`, and when it's worth contributing, mark its entry `Status: proposed-upstream` and run this skill — it produces the PR branch from the commit you already have.

**Never merge `custom/main` (or a branch off it) into the PR** — that drags every other customization into the author's history. The branch is built by **cherry-picking only that customization's commit(s) onto `upstream/main`** (the read-only clean mirror — there is no local clean `main`), so the author sees their code plus your one change. The skill picks the entry (by slug, or any marked `proposed-upstream`), finds its commit(s) on `custom/main`, branches `pr/<slug>` off `upstream/main`, cherry-picks in order, drops all fork-flow bookkeeping from the PR unless you explicitly want it (`.fork/`, `.fork-flow/`, `.claude/skills/`, `.pi/skills/`, the Fork Maintenance memory section in `CLAUDE.md`/`AGENTS.md`, and kit `.gitattributes`), and verifies the change in isolation. Resolve cherry-pick conflicts toward upstream's *current* code, never by pulling in other fork files. It then drafts the PR title/body for the author's project and opens the PR against upstream with `gh pr create` — base = upstream's default branch, head = your fork branch (`<origin-owner>:pr/<slug>`, since the branch lives in your fork, not upstream) — then prints the PR URL, end to end. Write the PR commit and description with upstream-appropriate wording — no `custom:` prefix and no `.fork/CHANGES.md`/registry wording, which mean nothing to the author.

The entry stays `Status: proposed-upstream` on `custom/main` so `./.fork/audit.sh` keeps it on the DROP CANDIDATES list. When the author merges it, retire the local copy at the next `upstream-update` — the change then arrives through upstream like any other.

## Registry — `.fork/CHANGES.md` (one entry per customization)

Each entry starts with a `## <slug>` heading (exactly two `#` and a space; a non-empty slug). `verify.sh` lints the registry first and **fails the gate** on a malformed entry heading (`##slug` with no space, or an empty `## `) so a typo can't silently drop the next entry's `Verify`. `### subheadings`, prose, and fenced code blocks are fine.

- **Reason** — one sentence: why it exists.
- **Touches** — files/symbols it depends on; `;`-separated, grep-friendly.
- **Verify** — a command, or `manual: <what to look at>`. `verify.sh` runs non-`manual:` ones (non-zero fails); unmarked prose runs and fails. Each runs with **stdin closed** (`</dev/null`), so a `cat`/`grep`/`read`-style Verify can't swallow the rest of the registry.
- **Symbols** — `name@path` upstream symbols; add only when a same-signature behavior change could break you silently. Derive with `lsp references`, not memory.
- **Drift-if** — the condition that would *silently* break it. If present, `Verify` MUST be a runnable command (your tripwire): make the condition true once, watch it fail, assert the real value — not a surface string that survives the break.
- **Status** — optional; set `proposed-upstream` / `superseded` so `audit.sh` reminds you to retire it.

## Layout

```
custom/main         your daily branch          custom/<slug>      larger change, squash-merged
upstream/main       read-only upstream mirror   update/upstream-*  temp branch for one merge
pr/<slug>           clean PR branch off upstream/main (cherry-picked customization, sent to the author)

.fork/CHANGES.md           registry (Reason, Touches, Verify, Symbols, Drift-if, Status)
.fork/MERGES.md            per-merge journal
.fork/verify.sh            the gate — --fast | --registry | full (runs every Verify)
.fork/brief.sh             pre-merge risk briefing (rename/delete/glob-aware)
.fork/conflict-context.sh  per-file conflict hunks + upstream log + matching entries
.fork/audit.sh             periodic health: fork delta, orphans, unregistered, drop candidates
.fork/hooks/               commit-msg reminder + merge gate (pre-commit, pre-merge-commit)
.gitattributes             merge=ours overrides (last resort) + optional mergiraf driver
```

Per-clone setup is one-time and not carried by copied files — run `install.sh --setup`. It applies the git config (rerere, zdiff3, `merge.ours.driver`, hooks path) and, with the `gh` CLI, forks the upstream into your account (or creates a new repo) so `origin` = your fork and `upstream` = the original, then detects the default branch, creates `custom/main`, and pushes it. Re-running is safe (it won't re-fork or clobber remotes/branches). Flags: `--no-github` (git config + local `custom/main` only), `--upstream <url>` (name the upstream explicitly), `--default-branch <b>`, `--public`/`--private` (visibility of a newly created repo).
