# claude-skills

[![CI](https://github.com/thatmike1/claude-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/thatmike1/claude-skills/actions/workflows/ci.yml)

I use these skills to keep track of work across Claude Code and Codex. You can [install](#install) just the ones you want.

The screenshots use invented sessions, threads and tasks from a team building an ordering system for a bakery.

## [peek](peek/SKILL.md) reads another session without interrupting it

The bakery sold 13 loaves but only baked 12. Has the agent reproduced the bug yet? `peek` reads the last few messages and tool calls straight from the session log. Run it again with `--since 6` to see only what happened after this exchange.

![peek shows two orders going through for the last loaf and prints the cursor for the next check.](docs/screenshots/peek.png)

## [thread-explainer](thread-explainer/SKILL.md) shows which threads need you

An agent sorts your open [T3 Code](https://github.com/pingdotgg/t3code) threads by what each needs from you. You can pick Friday’s cutoff time right away. For the bake list, you need to compare two layouts first. Hide a thread on the local page and it stays hidden until there’s new activity.

![Four threads grouped by whether you can reply now or need to look at something first. The cutoff thread is expanded.](docs/screenshots/thread-explainer.png)

## [orchestrate](orchestrate/SKILL.md) splits a task across agents

One agent writes the test, another fixes checkout, and a third reviews the result against the original request without seeing the workers’ reports. The lead keeps a [Markdown ledger](orchestrate/references/delegation.md#ledger-schema) of who owns each file, why it chose each model and which checks have passed.

![The checkout ledger shows the test verified, the stock update under review and a read-only review assigned to Opus.](docs/screenshots/orchestrate.png)

## Skills

| Skill | What it does | Needs |
|---|---|---|
| **Sessions** | | |
| [peek](peek/SKILL.md) | List live sessions on Linux or read a Claude Code, Codex or Antigravity transcript | Node 22 |
| [scan](scan/SKILL.md) | Answer a question about your past Claude Code conversations | Node 22; [cc-browse](https://github.com/thatmike1/cc-browse) optional, makes search ~60x faster |
| [thread-explainer](thread-explainer/SKILL.md) | Group open T3 threads by what you need to do next | Node 22, T3 Code |
| [settle-sweep](settle-sweep/SKILL.md) | One line per open T3 thread: settle it, it needs you, or still running | Node 22, T3 Code |
| [morning](morning/SKILL.md) | Daily briefing from yesterday's sessions, git and notes, with a plan | Node 22 |
| [evening](evening/SKILL.md) | End-of-day receipts: what actually got done, with wall-clock time shared fairly across parallel sessions | Node 22, morning |
| **Delegate** | | |
| [orchestrate](orchestrate/SKILL.md) | Split work among Claude or Codex agents and check the results | Codex CLI optional |
| [arena](arena/SKILL.md) | Same prompt to three candidates, ranked against a rubric written first, the best parts grafted into one result | T3 Code |
| **Think and design** | | |
| [oocl](oocl/SKILL.md) | Recompose a page stuck in a narrow centred column so the width carries content | nothing |
| [goblin](goblin/SKILL.md) | Thought structuring: braindump to tasks, decompose, estimate, decide | nothing |
| [wonder-pill](wonder-pill/SKILL.md) | Divergent ideation: invert the hidden assumptions, branch them, render the map as a local page | Node 22 |

arena is adapted from [pstack's arena](https://github.com/cursor/plugins) and wonder-pill from [ara-mkr/Wonder-Pill](https://github.com/ara-mkr/Wonder-Pill), both MIT, with their notices kept in the skill folders. goblin is inspired by [goblin.tools](https://goblin.tools). morning, evening, orchestrate, arena, goblin and wonder-pill work but are not in my daily rotation any more.

## The rest of the setup

These are the general parts of a larger private setup: a day helper that lives in one pinned thread and plans the day out loud, an attention queue of one-thing blocks, on-page feedback notes left on running apps for agents to work through, and about 60 skills shared by Claude Code and Codex from one manifest. More at [thatmike1.dev](https://thatmike1.dev).

## Engineering notes

- `shared/` holds transcript parsers for Claude Code, Codex and Antigravity plus a reader for T3 Code's state, with the facts the formats do not advertise written down in [CLAUDE.md](CLAUDE.md): a subagent's transcript records its parent's session id, so identity comes from the file path, and workflow folders nest exactly one level.
- `pnpm test` runs 100+ tests over the parsers and the T3 readers, plus a check that no skill file names a person or a private path. CI runs it on every push.
- Skill scripts use only built-in Node modules. The installer includes `shared/` for skills that import it.

## Install

```bash
git clone https://github.com/thatmike1/claude-skills.git
cd claude-skills
node install.mjs
```

The installer is a React app in the terminal, built with [ink](https://github.com/vadimdemedes/ink), because we can. It needs Node 22+ and pnpm, and installs its own dependencies on first run. It finds every folder with a `SKILL.md`, asks whether to symlink (edits here stay live) or copy (standalone, with the `shared/` parsers copied alongside), runs setup for skills that need it, and installs into `~/.claude/skills/`, plus any subagent definitions a skill ships into `~/.claude/agents/`. `node install.mjs --dry-run` previews without writing.

Or by hand:

```bash
ln -s /path/to/claude-skills/peek ~/.claude/skills/peek      # symlink
cp -r /path/to/claude-skills/goblin ~/.claude/skills/goblin  # copy
```

## Licence

[MIT](LICENSE). arena and wonder-pill keep their upstream MIT notices.
