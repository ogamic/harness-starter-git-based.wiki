🌐 **English** · [[Tiếng Việt|The-File-Board-vi]]

# The File Board

Your board of record is **markdown files in `management/`**. `git` is the whole backend.

```
backlog/NNNN-slug.md     one work item per file
backlog/STATUS.md        the index: Open / Awaiting Owner / Epics / Closed
bugs/NNNN-slug.md        one bug per file
bugs/STATUS.md           the index: Open / Awaiting Owner / Closed
decisions/NNNN-slug.md   ADRs — why the workspace is the way it is
decisions/README.md      ADR template + index
decisions/CANDIDATES.md  open questions, not yet decided
```

## Source of truth

- The **folder** decides which tickets exist.
- Each ticket's `**Status:**` line decides its lane.
- `STATUS.md` is a hand-maintained **view** of the folder. It can lag — that's expected, and the [[board-doctor skill|Skills]] reconciles it.

## Numbering

Four digits, kebab-case slug: `backlog/0002-fix-login-typo.md`.

**Derive the next ID from the folder, never from `STATUS.md`:**

```bash
ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1
ls bugs/    | grep -E '^[0-9]{4}' | sort | tail -1
```

The `grep` matters: without it, `STATUS.md` sorts last and you'd read it as the "previous" ID. Empty output means no tickets yet — start at `0001`. Because `STATUS.md` lags, trusting it for IDs is how two tickets end up sharing a number.

Backlog and bugs are numbered independently. ADRs start at `0000` (the retroactive baseline); forward decisions count up from `0001`.

## Lanes

| Lane | Meaning |
|---|---|
| **Open** | The PM and agents can act now. Columns: `ID · Title · Priority · Status · Agents` |
| **Awaiting Owner** | Built or decided — waiting on *your* commit, deploy, review or decision. **Not** open work. Columns: `ID · Title · Waiting on · Detail` |
| **Epics** | Backlog only. Multi-ticket initiatives, each listing its child tickets and their lanes. Check here before opening a sibling. |
| **Closed** | Done, nothing needed from you |

Only you clear the Awaiting Owner lane.

## A ticket file

Templates live in `templates/ticket.md`: a **light** template for small items and a **PRD-style** template for meaty, multi-phase ones. Tickets use bold header lines, not YAML frontmatter:

```markdown
# Backlog 0002: Fix typo on the login page

**Status:** Open
**Priority:** Low
**Surfaces:** app
**Opened:** 2026-10-01
**Reported by:** Owner

## Context

The login heading reads "Sign in to you account".
**Auto-persisted:** Yes — rubric (1 surface / correction / no call / internal)

## Plan

- app: correct the heading copy on the login view.
- Out of scope: any other copy changes.

## Outcome

<!-- filled post-execution -->
- Files changed: `<path:line>`
- Verified via: <build / tests with counts / manual smoke>
- Evidence: <what proved it works>
- Harness delta: <what this taught the system, or "None">
```

## Lifecycle, by example

1. **Search first.** Scan Open + Awaiting Owner + Epics in `STATUS.md`, then `grep -ril login backlog/ bugs/`. Related ticket found → extend it or add a phase; don't open a sibling.
2. **Open.** Write `backlog/0002-fix-login-typo.md` from the template; add a row under **Open** in `backlog/STATUS.md` in the same change.
3. **Work.** The PM delegates with the file path + body as the spec. While the ticket is unfinished, **rewrite** its sections in place when scope changes — no "Amendment rev 2" sections.
4. **Close.** Fill **Outcome** with the evidence and a harness delta, set `**Status:** Done` and move the row to **Closed** — or, if it needs your commit or deploy, set `**Status:** Awaiting Owner` and move it there.
5. **Freeze.** A Done ticket is an immutable record. Related new work is a new ticket.

## Epics

When an initiative spans several tickets, add an entry under `## Epics` in `backlog/STATUS.md` listing every child and its lane, and put `**Epic:** <name>` in each child. New related work goes under the Epic as a phase.

<!-- TODO(owner): the starter has no example Epic entry, so its exact shape in STATUS.md is up to you. Add an example here once you settle on one. -->

## Decisions (ADRs)

Cross-cutting choices — operating model, agent conventions, permissions, tooling — become ADRs in `decisions/`, using the template in `decisions/README.md` (also `templates/adr.md`). Record the choice **and** its rationale. When a decision is reversed, mark the old ADR `Superseded by NNNN` rather than deleting it, and add the new one to the index in `decisions/README.md`.

Questions you haven't decided yet go in `decisions/CANDIDATES.md` — promote them to a numbered ADR when resolved.

## Naming

`kebab-case` for files and slugs; `ALL_CAPS` for index files (`STATUS.md`, `CANDIDATES.md`). (ADR 0000.)
