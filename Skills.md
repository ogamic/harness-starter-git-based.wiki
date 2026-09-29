🌐 **English** · [[Tiếng Việt|Skills-vi]]

# Skills

Skills are packaged procedures the PM **executes** — checklists, not reading material. Each one exists to enforce a playbook rule that's easy to skip when you're moving fast, and each ends by reporting what it did (or where it stopped) as data.

Source: `management/skills/<name>/SKILL.md`. The generator copies each skill listed under `skills` in `agents/manifest.json` verbatim into `.claude/skills/`, `.codex/skills/` and `.agents/skills/`.

The PM runs a skill when the situation matches its description. You can also ask for one by name ("run board-doctor"). In Antigravity, skills are invoked as `/<name>`.

| Skill | Run it when… | Rule it protects |
|---|---|---|
| [`ticket-new`](#ticket-new) | Opening a backlog or bug ticket | Search before open · ID from the folder · rubric before persisting |
| [`ticket-close`](#ticket-close) | Finishing a ticket | Evidence bar with counts · the harness delta |
| [`board-doctor`](#board-doctor) | `STATUS.md` feels out of sync | `STATUS.md` lags the folder by design |
| [`ingest`](#ingest) | Bringing an existing pile of docs onto the board | Classify → confirm → write; never bulk-import blind |

## ticket-new

1. **Search** the Open, Awaiting Owner and Epics sections of `STATUS.md`, then `grep -ril <keyword> backlog/ bugs/`. A related ticket → extend it or add a phase, and stop for your call unless it's an obvious phase.
2. **Next ID from the folder:** `ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1`, then increment (empty → `0001`).
3. **Pick a template** from `templates/ticket.md`: light or PRD-style.
4. **Run the four-signal rubric.** All Auto → persist and delegate, naming the rubric line in Context. Any Ask → draft, present, wait for your approval.
5. **Write** `backlog/NNNN-slug.md` (or `bugs/…`). If the title needs "and", split it.
6. **Add the row** to the **Open** lane of `STATUS.md`.

Reports: the path written, the rubric verdict, and anything it extended instead.

## ticket-close

1. **Check the evidence bar:** tests with counts or build with the tool named, **and** behavior observed where it runs. Anything missing → it refuses to close, says what's missing, and leaves the ticket in progress.
2. **Fill Outcome:** `Files changed`, `Verified via`, `Evidence`.
3. **Write the harness delta** — mandatory, even if it's "None" — and act on it now (playbook edit, ADR, or new ticket).
4. **Move the lane:** fully done → **Closed**; needs your commit / deploy / review / decision → **Awaiting Owner**.
5. **Freeze** the body. New related work gets a new ticket.

Reports: the new lane, the evidence (with counts), and the harness delta plus where it was folded in.

## board-doctor

Audits `backlog/` and `bugs/` against their `STATUS.md` files and rebuilds the index from the folder. Five checks:

1. **ID collisions** — two files sharing a number. Reported; you pick which one renumbers.
2. **Orphans** — files missing from STATUS, and STATUS rows pointing at missing files.
3. **Lane drift** — a ticket's `**Status:**` disagrees with its STATUS lane. The body wins.
4. **Stale Awaiting Owner** — flagged for a nudge, never moved (only you clear that lane).
5. **Next-ID safety** — the folder's max ID is at least STATUS's max ID.

It rebuilds the derivable columns (ID, title, priority, lane) and **preserves** columns that exist only in STATUS (`Agents`, `Waiting on`, `Detail`). It shows the diff and confirms with you before writing anything surprising. It never edits a ticket body to match STATUS.

## ingest

For onboarding an existing docs pile — a markdown folder, a wiki export, a legacy `docs/` tree.

1. **Inventory** every file under the source path (it asks for one if you didn't give it).
2. **Classify** each into `backlog/`, `bugs/`, `decisions/`, `projects/<name>/documents/`, or **drop**.
3. **Propose the mapping and stop** — a table of source → target → bucket → rationale, plus dropped and ambiguous items. Nothing is written until you approve.
4. **On approval, write** — IDs from the folder, templates filled, original date and an `Ingested from: <path>` provenance line kept, unknown Status/Priority marked `UNKNOWN — Owner to set`. Then rebuild both `STATUS.md` files using board-doctor's reconcile step.
5. **Report** counts per bucket, dropped and ambiguous items.

It re-homes content; it doesn't rewrite it. Running it twice skips files it already ingested (by provenance line).

## Adding your own skill

A skill earns a slot only if it enforces a rule people and agents reliably get wrong. If you can't name the playbook rule it protects, it doesn't belong.

1. Create `management/skills/<name>/SKILL.md` with `name` and `description` frontmatter (see an existing skill).
2. Add `<name>` to the `skills` array in `agents/manifest.json`.
3. Run `node scripts/sync-agents.mjs`, then commit source and output together.

Keep it under 12,000 characters (Antigravity's cap).
