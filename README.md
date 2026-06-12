# claude-memory-vault

Give Claude a memory you own: an Obsidian vault as the persistent brain across every session, with rules that stop it from confidently remembering things wrong.

## The problem

Every new Claude session starts amnesiac. Built-in memory features help, but they're opaque — you can't see what's stored, can't fix what's stale, and can't carry it between tools. Meanwhile your actual context (projects, decisions, preferences, infrastructure) lives in your head and gets re-explained forever.

## The twist

A plain-markdown memory architecture you fully own, built on three rules learned the hard way:

1. **One canonical folder wins.** A single `00-Canonical/` directory is the highest-precedence source of truth. Everything else — memory files, old notes, conversation history — ranks below it, explicitly.
2. **Uncited = not canonical.** Every fact in the vault carries a source and date. A note without citations is a rumor with formatting.
3. **Capture is a workflow, not a hope.** A `/done` command ends each work session by extracting what's new — decisions, state changes, blockers — drafting the vault update, and writing it on approval. Knowledge gets banked the moment it exists, because "I'll write it down later" means never.

## Install

```bash
git clone https://github.com/nradawg/claude-memory-vault.git
cd claude-memory-vault && bash install.sh
```

## Use

```
/claude-memory-vault
```

First run scaffolds the vault structure (canonical folder, projects, session logs, archive) and writes the precedence rules into your Claude config. After that, `/done` at the end of any session captures what happened.

## The structure

```
Vault/
├── 00-Canonical/         # source of truth — profile, projects, infrastructure
│   └── projects/         # one facts-file per project, every fact cited
├── 10-Sessions/          # dated session logs: what happened, decisions, next step
└── 99-Archive/           # nothing gets deleted, things get moved
```

MIT licensed.
