@../agents/AGENTS.md

## How much to check

- Run the tests for what you changed once, and the full suite once at the end.
- Don't benchmark, compare old and new, or re-run passing tests unless I ask or the project's verification skill requires it.
- For a bug that's hard to reproduce, or a risky change (migration, DB write, billing), check as much as you need to.
- Do what I asked. List other work worth doing at the end and leave it alone.
- Judge other agents' findings on their evidence. Their objection is not a reason to stop, and their approval is not mine.
- On long work, give a short update when you start a major part, change the plan, or launch something slow.

## Workflow model

In Workflow scripts, pick `model` per stage. Leave `effort` at the session default except `low` for mechanical stages.
- Fan-out with explicit criteria (per-item research, compare, verify): `sonnet`. Keep the session model only when the judgment is subtle.
- The single stage that merges everything: the session model or `fable`.
- One model and effort for every agent in a fan-out. Note each phase's choice in `meta.phases[].model`.

## Skills repo

The user's own skills live in `ChaeHyunIM/skills`, cloned at `~/Desktop/skills`. Create or edit them there and follow that repo's `AGENTS.md` — even when `/skill-creator` says to write into `~/.claude/skills/` or `~/.agents/skills/`.

Skills under `~/.agents/skills/` and `~/.claude/skills/` are `npx skills` copies, including the user's own: never edit them. Once a new skill is pushed, install it with `npx skills add ChaeHyunIM/skills -g --skill <name>`. Never run `npx skills update --discover` without skill names: it installs every new skill from every tracked source, including external repos where only some skills were chosen.

## Never print secrets

Never `cat` / `Read` a secret file — `.env`, `.env.local`, `.dev.vars`, `.dev.vars.local`. **A masking `sed` is not an exception**: an incomplete pattern leaks the real value into the transcript, and once it is in the log, rotation is the only remedy.

Work without reading the values instead:
- Counting or listing keys: `grep -c`, `grep -oE '^[A-Z_]+='`.
- Editing or renaming: `sed -i ''` in place — no output.
- If a value genuinely must be known, ask the user for it. Do not print it.

## Billable work stays inside the approved scope

For anything that costs money (Cloudflare Images transformations, paid API calls, bulk storage), the approved scope is **the exact target the user named**. "Just run it all at once" approves the axis under discussion, not an adjacent one (another format, table, or surface). Finding a gap mid-task is not authorization to widen.

When an extra target appears, keep the order: (1) confirm from the code that a real consumer exists, (2) compute the cost, (3) report and get approval — then bake. "Completeness" and "while we're at it" are not reasons. Report the remainder as a list instead.

Why this is a hard rule: some services bill per request, and deleting the output refunds nothing.
