---
name: claude-memory-vault
description: Scaffold and run an Obsidian-vault memory system for Claude — canonical source-of-truth folder, cited facts, session capture workflow. Use to set up persistent cross-session memory or to capture a session's knowledge before it evaporates.
---

# Claude Memory Vault

Two modes: **scaffold** (first run) and **capture** (end of any work session).

## Scaffold mode

1. Ask where the vault lives (default: `~/Documents/Vault`; Obsidian users point at their existing vault).
2. Create the skeleton:
   - `00-Canonical/` with starter files: `profile.md` (who the user is, how they work), `active-projects.md` (the index), `infrastructure.md` (machines, tools, accounts — never credentials), `projects/` (one file per project)
   - `10-Sessions/` with a `_README.md` explaining the log format
   - `99-Archive/` — the no-delete zone; outdated notes get MOVED here, never erased
3. Write the **precedence ladder** into the user's Claude config (CLAUDE.md or equivalent):
   ```
   1. 00-Canonical/          — wins all conflicts
   2. assistant memory files — verify against canonical when they disagree
   3. config/instructions
   4. project files/code     — truth for code questions
   5. old notes              — verify before using
   6. conversation history   — evidence only, never ground truth
   ```
4. Establish the iron rule in every canonical file's header: every fact ends with `*(source: <where>, <date>)*`. Uncited facts get treated as guesses.

## Capture mode (the /done flow)

At the end of a work session:

1. **Identify** — which project was this? What was the topic, the outcome, the state at exit (done/paused/blocked)?
2. **Filter hard** — save only what a future session can't re-derive:
   - Decisions, especially ones that went against the obvious choice (capture WHY)
   - State changes: files created, configs changed, things enabled/disabled
   - Blockers + the exact next step to unblock
   - NOT: what the code looks like (code is the truth), step-by-step recaps, generic observations
3. **Draft both writes** and show the user before writing:
   - Project facts file: new bullets under `## Facts`, each cited `*(source: session YYYY-MM-DD)*`
   - Session log: new file `10-Sessions/YYYY-MM-DD-<slug>.md` with What happened / Decisions / Open / Next step
4. **Write on approval.** Update the project's `last_session_update` date.

## Maintenance rules

- Conflicts between vault files get surfaced and resolved by precedence — never silently smoothed over.
- A periodic audit (monthly or when things feel stale) walks canonical files checking: citations present? dates plausible? contradictions? Files that fail get flagged, not auto-fixed.
- Credentials never enter the vault. Reference where a key lives ("in 1Password under X"), never the key.
- Better five high-signal lines than fifty low-signal ones. The vault's value is its signal density.
