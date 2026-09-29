🌐 **English** · [[Tiếng Việt|PM-Playbook-in-Practice-vi]]

# PM Playbook in Practice

The full rules are in `management/pm-playbook.md`. This page shows them applied. The playbook is a reference example — tune the rubric to your own risk tolerance, but treat changing it as a deliberate policy edit.

## Who does what

- **Owner (you)** — accountable. You gate product decisions, decision acceptance, contract changes, and every irreversible action.
- **PM agent** — the agent you launch in `management/`. Discusses intent, scopes, writes tickets, delegates, logs outcomes. **Never writes implementation code.**
- **Sub-agents** — one per surface (`api`, `app`, `android`, `ios` in the starter), each fenced to its own folder. Plus `ops`, the only agent allowed at the public edge.

**Why the PM never codes:** each surface's conventions live with its sub-agent and its `documents/`. A PM that edits code directly bypasses them.

## The flow

```
Intent → discuss → plan
  → search the board (extend, don't duplicate)
  → autonomy rubric: all four Auto?  yes → persist + delegate, report "started"
                                     no  → you approve the plan first
  → write the ticket file + STATUS.md row
  → delegate (the brief IS the ticket)
  → sub-agent returns evidence as data
  → PM logs Outcome in the ticket, moves the lane
  → short report to you
```

## The autonomy rubric

The PM persists and starts work on its own only when **all four** signals say Auto:

| Signal | Auto | Ask |
|---|---|---|
| Blast radius | 1 surface / 1 sub-agent | Cross-surface |
| Change type | Correction (fix, typo, doc fix, revert) | Addition (feature, endpoint, screen) |
| Product decision | None — one clear answer | Any "A or B?" |
| Contract | Internal only | Anything a consumer relies on: API shapes, permissions, CLI flags, DB schema, published URLs |

Anything touching a public deploy, DNS or a registry is **never** auto — that's the `ops` gate and needs your explicit go for that specific action.

An auto-persisted ticket names the line that authorized it in its Context: `Auto-persisted: rubric (1 surface / correction / no call / internal)`. You can course-correct afterwards by editing the ticket.

## Delegation briefs

A good brief makes the sub-agent self-sufficient:

1. **The ticket** — its path and body are the spec. Paste the relevant body.
2. **Constraints as constraints** — the contract to honor, the fields it may not reshape.
3. **Scope fence** — which folder is theirs; no git commands unless asked.
4. **The verification bar**, plus: "your final message is data for the PM, not prose for the user."

## The evidence bar

"Done" means proof in the ticket's **Outcome** section:

- Tests green **with counts**; builds green **with the tool named**.
- Behavior observed where it runs — dev-server smoke, binary boot, DOM render check, a real request.
- The PM re-checks anything cheap to verify instead of relaying the agent's word.

Every close also answers **Harness delta**: what did this ticket teach the system? "None" is fine; leaving it blank isn't. If there is a lesson, the PM acts on it right away — a playbook edit, an ADR, or a new ticket.

## Worked example: an Addition that needs your go

**You:** "Users should be able to export their data as CSV."

**PM — search:** scans `backlog/STATUS.md`, runs `grep -ril export backlog/ bugs/`. Nothing related.

**PM — rubric:**

| Signal | Verdict |
|---|---|
| Blast radius | `api` (new endpoint) + `app` (button) → **Ask** |
| Change type | New feature → **Ask** |
| Product decision | Which fields? All users or admins only? → **Ask** |
| Contract | New endpoint + response shape → **Ask** |

**PM — to you:** a short plan: a PRD-style ticket, Phase 1 `api` adds the export endpoint, Phase 2 `app` adds the button; the open questions (fields, who may export); a `## Contract` section pinning the endpoint and response shape before either agent starts.

**You:** answer the questions and approve.

**PM — persist:** `ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1` → `0002`, so it writes `backlog/0003-csv-data-export.md` and adds it to **Open**. (If this grows into several tickets, it becomes an Epic.)

**PM — delegate Phase 1** to `api`:

> Ticket `backlog/0003-csv-data-export.md`, Phase 1. [body pasted]. The response shape in `## Contract` is fixed — flag, don't change it. Touch only `../projects/api`. No git. Verification: build with the tool named, tests with counts, a real request against the running server. Your final message is data for the PM, in the shape of `documents/response-format.md`.

**`api` returns:**

```
Ticket: backlog/0003-csv-data-export.md
Status: done
Changed: <path:line>, <path:line>
Verified: tests: <N> passed / build: green (tsc) / request: GET <path> → 200
Evidence: <test summary, response headers and first rows>
Notes: none
Harness delta: None
```

**PM:** logs Phase 1 in the ticket's Outcome, then delegates Phase 2 to `app` against the same contract. When both phases clear the evidence bar, the ticket goes to **Awaiting Owner** for your review and commit — then **Closed**.

## What the PM does *not* do

- Write implementation code.
- Decide scope unilaterally on anything that fails the rubric.
- Fold in fixes it spots mid-task — those become a new ticket (the rubric decides whether it needs your go).
