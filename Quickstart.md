🌐 **English** · [[Tiếng Việt|Quickstart-vi]]

# Quickstart

From template to your first closed ticket. You need `git`, **Node.js 18 or newer** (to run the generator), and at least one of Claude Code, Codex or Antigravity.

```bash
node --version   # v18.0.0 or higher
```

## 1. Get your own copy

Click **[Use this template](https://github.com/ogamic/harness-starter-git-based/generate)** on GitHub to create your own workspace repo, then clone it:

```bash
git clone <your-workspace-repo-url> my-workspace
cd my-workspace/management
```

Or clone the starter directly:

```bash
git clone https://github.com/ogamic/harness-starter-git-based.git my-workspace
cd my-workspace
git remote set-url origin <your-repo-url>   # so your first push doesn't target ogamic
cd management
```

## 2. Launch your agent in `management/`

Always start your coding agent **from `management/`**, not the repo root. That folder is the hub — the PM agent's home — and it's where each harness finds its config:

- **Claude Code** reads `CLAUDE.md`, which imports `AGENTS.md`, and loads sub-agents from `.claude/agents/`.
- **Codex** reads `AGENTS.md` and loads custom agents from `.codex/agents/`.
- **Antigravity** reads `AGENTS.md` and loads roles and skills from `.agents/skills/`.

Details: [[Harness Setup|Harness-Setup]].

Optional sanity check that the generated config matches the source:

```bash
node scripts/sync-agents.mjs --check
# agent config is in sync.
```

## 3. First conversation

The main agent is your **PM**. It won't write code; it scopes and delegates. Try:

> Read AGENTS.md and pm-playbook.md, then show me what's on the board.

It should point you at `backlog/STATUS.md`, which ships with one example ticket: `0001-example-settings-screen.md`. That ticket is there to show the format — delete it (and its `STATUS.md` row) when you file your first real one.

Before building anything real, replace or delete the example stubs under `../projects/` — see [[Adding a Sub-project|Adding-a-Sub-project]].

## 4. First ticket, end to end

Say you have a web client in `projects/app` and want a typo fixed on its login page.

**Describe the intent.**

> The login page says "Sign in to you account". Fix the typo.

**The PM opens the ticket** (usually by running the [[ticket-new skill|Skills]]):

1. Searches `backlog/STATUS.md` and greps `backlog/ bugs/` for a related ticket.
2. Derives the next ID from the folder, not from `STATUS.md`:
   ```bash
   ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1
   ```
3. Runs the four-signal autonomy rubric. A one-surface typo fix is a correction with no product call and no contract change, so it can start without asking you.
4. Writes `backlog/0002-fix-login-typo.md` with `Auto-persisted: rubric (1 surface / correction / no call / internal)` in its Context, and adds a row to the **Open** lane of `STATUS.md`.

**The PM delegates** to the `app` sub-agent, passing the ticket path and body as the spec. The sub-agent works only inside `../projects/app` and reports back in the shape defined by `projects/app/documents/response-format.md`.

**The PM closes it** (the [[ticket-close skill|Skills]]): checks the evidence bar (build green with the tool named, tests with counts where they exist, behavior observed), fills the ticket's **Outcome** section including a **Harness delta**, sets `**Status:** Awaiting Owner`, and moves the row to **Awaiting Owner** — a code change still needs your review and commit.

**You commit, then close.** Review the change and commit it; the board is files, so the ticket, `STATUS.md` and the code change all land in git together. Then set `**Status:** Done` and move the row to **Closed** (or ask the PM to).

Anything bigger — a new feature, more than one surface, an "A or B?" call, or a change to something consumers rely on — fails the rubric, so the PM drafts a plan and waits for your go first. See [[PM Playbook in Practice|PM-Playbook-in-Practice]].

## Next

- [[The File Board|The-File-Board]] — lanes, numbering and lifecycle
- [[Harness Setup|Harness-Setup]] — running more than one tool
