🌐 **English** · [[Tiếng Việt|Adding-a-Sub-project-vi]]

# Adding a Sub-project

`projects/api`, `projects/app`, `projects/android` and `projects/ios` are **worked example stubs**. Keep them while you learn the pattern, then replace them with your own code — or delete them.

A sub-project has three parts: the **code folder** with its own `documents/`, a **role file**, and a **manifest entry**. Below, the new surface is called `worker`.

## 1. Create the project folder and its documents

```
projects/worker/
├── README.md                         what it is, stack, which agent owns it
└── documents/
    ├── architecture/01-overview.md   how it's built
    ├── coding-conventions.md         naming, layout, error handling, testing
    └── response-format.md            how its agent reports back to the PM
```

Copy the shape from an existing stub (`projects/api/` is a good start) and fill in the real rules. `documents/` is the sub-agent's **law**: it reads these first and stops on any conflict with a ticket rather than improvising.

- **`architecture/01-overview.md`** — layers, data model, anything an architectural call depends on. The stubs end with a `Last updated:` stamp; keep it current in the same edit.
- **`coding-conventions.md`** — the rules the agent must follow, stated as rules.
- **`response-format.md`** — the exact shape of the agent's final message. The `api` stub (`projects/api/documents/response-format.md`) uses:

  ```
  Ticket: <backlog/NNNN-slug.md>
  Status: done | blocked | needs-decision
  Changed: <path:line>, <path:line>
  Verified: <tests: N passed / build: green (tool) / request: <method path → status>>
  Evidence: <the concrete proof — test output summary, boot log line, response body>
  Notes: <gotchas, follow-ups, or a decision the PM must make>
  Harness delta: <what this taught the system, or "None">
  ```

  The other stubs adapt the `Verified` line to their surface (the `app` stub asks for a dev-server smoke and a DOM render check; `android` and `ios` for what was observed on a device).

Your code can live in this folder, or the folder can be its own repo — the README suggests keeping each real sub-project as its own repo.

<!-- TODO(owner): say how you recommend nesting a separate repo here (submodule, gitignored clone, sibling checkout). The starter doesn't prescribe one. -->

## 2. Write the role file

Create `management/agents/worker.md` — prose only, **no YAML frontmatter**. Base it on `management/templates/agent.md` or an existing role such as `agents/api.md`. A good role file has:

- **Ownership:** "You own `../projects/worker` and nothing else."
- **Your surface:** the stack, and "`../projects/worker/documents/` is your law."
- **Read on demand:** a table of *when you're about to X → read file Y*.
- **How you work:** the ticket path + body is the spec; out-of-scope observations go back to the PM; contracts are flagged, never changed silently.
- **Verification bar:** build green with the tool named, tests with counts, behavior observed where it runs.
- **Scope fence:** touch only `../projects/worker`; no git commands unless the PM asks.

Keep it well under **12,000 characters** — Antigravity's cap. Push detail into `documents/` instead.

## 3. Register it in the manifest

Add an entry to the `agents` array in `management/agents/manifest.json`:

```json
{
  "name": "worker",
  "description": "Use this agent for the background worker at ../projects/worker — <stack>. Owns <what>. Do NOT use for the backend (api), the web client (app), the hub, or the board.",
  "codex": {
    "model_reasoning_effort": "high",
    "sandbox_mode": "workspace-write"
  }
}
```

- `name` must match the file name `agents/worker.md`.
- `description` is what every harness uses to **route** work to this agent — say what it owns and what it must *not* be used for.
- An optional `claude` object takes `tools` and `model`; omit either to inherit the harness default.
- Surface agents use `sandbox_mode: "workspace-write"`. Only `ops` gets `danger-full-access`.

Also update the other agents' "Do NOT use for…" lines and the surfaces table in `AGENTS.md` so routing stays unambiguous.

## 4. Re-sync

```bash
cd management
node scripts/sync-agents.mjs
```

You should see `wrote .claude/agents/worker.md`, `wrote .codex/agents/worker.toml` and `wrote .agents/skills/worker/SKILL.md`. Then:

```bash
node scripts/sync-agents.mjs --check
```

## 5. Commit source and output together

```bash
git add ../projects/worker agents/ .claude/ .codex/ .agents/ AGENTS.md
git commit -m "Add worker sub-project and agent"
```

## Removing or renaming a stub

Delete or rename `agents/<name>.md`, update the manifest, and re-run the generator. It prunes the orphaned `.claude/agents/<name>.md` and `.codex/agents/<name>.toml`.

**But** it does not prune `.agents/skills/<name>/` — delete that folder by hand:

```bash
rm -r .agents/skills/<old-name>
```

Also remove the stub from the tables in `AGENTS.md` and `pm-playbook.md`, and from other agents' "Do NOT use for…" descriptions.
