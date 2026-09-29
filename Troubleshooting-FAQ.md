🌐 **English** · [[Tiếng Việt|Troubleshooting-FAQ-vi]]

# Troubleshooting & FAQ

## "Stale generated files — run `node scripts/sync-agents.mjs`"

`--check` found generated config that no longer matches its source — someone edited `agents/`, `skills/` or the manifest without re-running the generator, or hand-edited a generated file.

```bash
cd management
node scripts/sync-agents.mjs
git add agents/ skills/ .claude/ .codex/ .agents/
```

If the stale file was a hand edit under `.claude/`, `.codex/` or `.agents/`, move that change into the source first — the sync overwrites it.

## "… is N chars — Antigravity caps rules files at 12000"

A role or skill is too long for Antigravity. The generator stops rather than emit a file Antigravity would truncate. Move detail into a linked doc (the sub-project's `documents/` for a surface agent) and re-run. Don't just trim until it fits if that drops rules.

`AGENTS.md` isn't measured by the generator — check it with `wc -c AGENTS.md`.

## "contains ''' — cannot emit as a TOML literal string"

A role body or description contains three single quotes in a row. Codex agents are written as TOML literal strings, which can't contain `'''`. Rephrase that line.

## A renamed or deleted agent still shows up in Antigravity

The generator prunes orphans in `.claude/agents/` and `.codex/agents/` only. Remove the old folder by hand:

```bash
rm -r .agents/skills/<old-name>
```

The same applies to a skill you removed from the manifest: delete its folder under `.claude/skills/`, `.codex/skills/` and `.agents/skills/`. `--check` won't flag these leftovers.

## My edit to `.claude/agents/…` disappeared

Generated files are overwritten on every sync. Edit `agents/<name>.md` (the body) or `agents/manifest.json` (description, `claude`/`codex` knobs) instead.

## The agent is editing code from the hub

The PM should never write implementation code. Usual causes:

- **You launched from the repo root**, not `management/`, so the harness didn't load `AGENTS.md` / `CLAUDE.md`. Relaunch from `management/`.
- **The request read like "just do it."** Ask for a ticket and delegation explicitly, and point it at the rule in `AGENTS.md`.
- **No sub-agent owns that folder.** Add one — see [[Adding a Sub-project|Adding-a-Sub-project]].

If code changed anyway, review or revert it and record a harness delta so the lesson lands in the playbook.

## `STATUS.md` doesn't match the ticket files

Expected — it's maintained by hand. Run the [[board-doctor skill|Skills]]. It rebuilds the index from the folder, keeps your `Agents` / `Waiting on` / `Detail` notes, and never edits ticket bodies.

## Two tickets have the same number

Someone took the next ID from `STATUS.md` instead of the folder. `board-doctor` reports collisions; you decide which one renumbers (rename the file and fix its STATUS row). From now on:

```bash
ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1
```

## The next-ID command returns `STATUS.md`

You left out the `grep`. `STATUS.md` sorts after the numbered files, so `ls | sort | tail -1` returns it. Use the command above.

## The PM started work I expected it to ask about

Check the ticket's Context for the `Auto-persisted: rubric (…)` line — that's the rubric verdict it relied on. If the verdict was wrong, correct the ticket and record a harness delta; if the rubric itself is too loose for you, tighten the Auto column in `pm-playbook.md`.

## A sub-agent says "done" with no proof

The evidence bar requires counts, the build tool named, and observed behavior. Run the [[ticket-close skill|Skills]] — it refuses to close without them. Also check the sub-project's `documents/response-format.md` asks for that evidence.

## Two tools are fighting over the same files

Don't run two harnesses in one checkout at once. Give each its own `git worktree` — see [[Harness Setup|Harness-Setup]].

## My Claude Code hook doesn't run under Codex or Antigravity

Right — hooks and permission deny-lists are Claude-Code-only. Anything that must hold everywhere belongs in a prompt (a scope fence, the `ops` gate) or in your explicit go. Run hook-style checks by hand under the other harnesses.

## Where do I put something the agent should remember?

On the board — a ticket, an ADR in `decisions/`, or a sub-project's `documents/`. Not in `~/.claude`, `~/.codex` or `~/.gemini`; those are private to one harness and unversioned.
