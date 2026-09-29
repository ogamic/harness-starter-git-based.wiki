🌐 **English** · [[Tiếng Việt|Graduating-to-Musher-vi]]

# Graduating to Musher

This git-based Gangline is the **free, fully open** tier, and it's built for **one person on one machine**. Its limits are structural, and they show up when a team does.

## Signs you've outgrown the file board

- `STATUS.md` keeps lagging the ticket files, and IDs start colliding.
- Two people — or two agents in parallel — edit the same lane and collide.
- A teammate who doesn't use git can't read or move the board.
- You need permissions, or a record of who did what.

`decisions/CANDIDATES.md` ships with this exact question as its example entry. When the trigger fires, resolve it into an ADR.

## Musher: the team version, in early testing

**Musher** is the team version of Gangline. It's still an experiment and in early testing. The idea is the same operating model with the board in a shared place that the whole team, including people who don't use git, can work from.

<!-- TODO(owner): add a link (waitlist, repo or site) when you want people to follow Musher. Keep this page free of Musher commands, setup or data-migration steps until those are public. -->

## What stays the same

Moving to a team board is meant to change **where the board lives**, not how you work:

- The **PM never codes**; sub-agents build.
- The **playbook**: flow, autonomy rubric, delegation briefs, evidence bar, harness delta.
- The **templates** and ticket shapes.
- The **sub-agents**, their role files, and `sync-agents.mjs` fanning them out to every harness.
- Each sub-project's **`documents/`** as its agent's law.

Until then, the file board is the whole system, and nothing in this starter depends on Musher.
