🌐 **English** · [[Tiếng Việt|Home-vi]]

# Gangline — git-based starter

> Many harnesses. One line.

## The problem

Coding agents are good at the task in front of them. What breaks is everything around it:

- You come back after three weeks, and nobody — not you, not the agent — remembers why it was built this way.
- You asked an agent to plan. It also rewrote the code, past the conventions that part of the codebase follows.
- An agent went ahead on a call that was yours to make.
- The agent says done. Nothing proves it.
- Your Claude Code setup and your Codex setup quietly say different things.

These are team problems, and they show up on day one even when you work alone: you-in-three-weeks is a teammate with no memory.

## What Gangline is

In dog sledding, a harness lets a dog pull. The *gangline*, and the musher holding it, decide where the team goes. Gangline applies that to software work: your harness (Claude Code, Codex, Antigravity) runs the agents, subagents included, and Gangline is the operating model and the record around them. One PM agent plans and delegates, one sub-agent owns each part of the codebase, you make the calls that are yours, and every ticket, decision and result lives in your repo. Each role is generated into every tool's own subagents (skills in Antigravity), so the team survives a switch of tools or a closed session.

This starter gives you that operating layer as plain files in a git repo:

- **A PM agent that never codes.** You talk to one agent. It scopes work into tickets and delegates to one sub-agent per surface.
- **An org chart for agents.** Each sub-agent owns one folder. What an agent may do without asking you is written down in the [[PM Playbook in Practice|PM-Playbook-in-Practice]] autonomy rubric.
- **A board that's just files.** Tickets, bugs and decisions are numbered markdown files, indexed by `STATUS.md`. No database, no service, no account.
- **One definition, every harness.** Roles and skills are written once and generated into Claude Code, Codex and Antigravity config by `management/scripts/sync-agents.mjs`.

## Who this starter is for

**One person, one machine.** The file board is deliberately simple: `git` is the whole backend and `STATUS.md` is maintained by hand.

If a **team** is on the way — a second human (especially a non-technical one), agents working in parallel on the same board, or a need for permissions and an audit trail — the board outgrows files. For that there's **Musher**, the team version, in early testing. This git-based starter is the free, fully open tier and works on its own. See [[Graduating to Musher|Graduating-to-Musher]].

## Page map

| Page | Read it when… |
|---|---|
| [[Quickstart]] | You want to go from template to your first closed ticket |
| [[Harness Setup|Harness-Setup]] | You use Claude Code, Codex or Antigravity (or more than one) |
| [[The File Board|The-File-Board]] | You want to know how `backlog/`, `bugs/`, `decisions/` and `STATUS.md` fit together |
| [[PM Playbook in Practice|PM-Playbook-in-Practice]] | You want to see the flow, the rubric and the evidence bar applied to a real ticket |
| [[Skills]] | You want to know what `ticket-new`, `ticket-close`, `board-doctor` and `ingest` do |
| [[Adding a Sub-project|Adding-a-Sub-project]] | You're replacing the example stubs with your own code |
| [[Troubleshooting FAQ|Troubleshooting-FAQ]] | Something drifted, failed or surprised you |
| [[Graduating to Musher|Graduating-to-Musher]] | The file board is starting to strain |

## The repo in one picture

```
management/   ← the hub: launch your coding agent HERE
  AGENTS.md         the operating contract (every harness reads it)
  CLAUDE.md         one line: imports AGENTS.md for Claude Code
  pm-playbook.md    flow, autonomy rubric, evidence bar
  agents/           role prompts + manifest.json      ┐ source —
  skills/           procedures the PM runs            │ edit these
  scripts/          sync-agents.mjs (the generator)   ┘
  templates/        ticket, ADR and agent skeletons
  backlog/ bugs/ decisions/    the board
  .claude/ .codex/ .agents/    generated — committed, never hand-edited
projects/     ← example sub-projects: api, app, android, ios
```

## Author

**Kevin Nguyen** is a software engineer and founder based in Hà Nội who builds his own AI products end to end — backend, web, native mobile and infra. He built Gangline with Claude Code, by directing an agent, and runs his own products on this pattern.
He writes in Vietnamese at **[hikevin.me](https://hikevin.me)** about the part of building real software with AI that comes after the demo. GitHub: [@bangnguyenanh](https://github.com/bangnguyenanh).
