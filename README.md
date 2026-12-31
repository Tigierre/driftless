<img src="docs/icon.svg" width="72" height="72" align="right" alt="">

# Driftless

[![test](https://github.com/Tigierre/driftless/actions/workflows/test.yml/badge.svg)](https://github.com/Tigierre/driftless/actions/workflows/test.yml)

**Long Claude Code chats burn through your limits: every answer re-reads the whole conversation. Driftless closes the chat
at the right moment and opens the next one for you, already knowing where you were.**

<img src="docs/handoff.gif" width="880" alt="A Claude Code session: the context climbs to 148k tokens; Driftless says a fresh start now costs less and asks for the handoff; the agent writes DESIGN.md and the resume point in LOGBOOK.md, never NORTHSTAR.md; a fresh session opens by itself and resumes from the resume point at 18k tokens.">
<sub>An illustration drawn from Driftless' real messages; the numbers in it are an example.</sub>

I used to do this by hand: keep an eye on `/context`, ask for a handoff before the chat got too big, open a new one and tell
it where to pick up. Driftless is that habit turned into a plugin. Replayed on a real month of my work, it comes to **about
30% off the whole bill**, subagents included, compared with carrying each piece of work in one chat to the end.

## See what it would have saved you

Nothing to install, no tokens spent, nothing sent anywhere. In a folder where you have worked with Claude Code
(Node.js 20 or later; add `--all` for every project on your machine):

```
npx github:Tigierre/driftless audit
```

It replays your own past sessions and tells you what they would have cost. The last line of the table is Driftless:

```
Driftless audit: 17 sessions, 5 work chains, 1,199 requests.
...
The same work under each policy (main thread):
  Never reset               $138.16
  Fixed cap at 340k          $98.82    28.5% less
  Fixed cap at 250k          $92.25    33.2% less
  Fixed cap at 200k          $86.65    37.3% less
  Economic rule              $86.08    37.7% less
...
On the whole bill, with the subagents as they were: 30.4% saved.
```

<sub>Cut from a real run, in the folder where Driftless itself is written: a small history, so the margins are wide.</sub>

**It is made for work that lasts days.** If your chats are short it saves you nothing, and `audit` will say so.

## Install

```
/plugin marketplace add Tigierre/driftless
/plugin install driftless@driftless
```

You need **Node.js 20 or later** on your PATH: Claude Code's native installer does not bring it.

Then, once, open `claude` in the folder that holds your projects and accept "trust this folder". Without it, the first new
chat in each new project stops to ask. [Why, and how to try it on one project only](docs/install.md).

## What happens while you work

1. **You work as usual.** Driftless keeps the account of what carrying the conversation costs. A status line shows it, so you
   never need `/context`:

   ```
   Driftless · ctx 142k/260k (55%) · cache 37m · saved $67.82
   ```

2. **When starting fresh costs less than going on,** the agent writes down where things stand, in files inside your project.
3. **A new chat opens by itself** where you were working: a tab of the Claude Code panel in VS Code, the desktop app or a
   terminal window. It reads those files and goes on with the next step.

There is no threshold to tune. If you want one, ask for a cap of 260k, 340k or 400k tokens, or set
[your own](docs/how-it-works.md#when-it-hands-off). Bad moment? Say "not now".

What gets written down lives in three documents you can read, fix and commit:

| Document | What it holds | Who changes it |
|---|---|---|
| `NORTHSTAR.md` | The goal, in your words: why, how you'll know, what you don't want | Only you |
| `DESIGN.md` | How the project is made, what was decided, bugs solved and mistakes not to repeat, by topic | The agent, at every handoff |
| `LOGBOOK.md` | The last three tasks, the older ones in a line each, and where to resume | The agent, while working |

Every new chat starts from your goal in your own words, not from a summary of a summary. That is where the name comes from.

## Why not `/compact`?

- **You see what is kept.** `/compact` summarizes the conversation inside the conversation, and you don't choose what
  survives. Driftless writes it into your project, where tomorrow's chat, or another tool, can start from it.
- **It comes earlier.** Auto-compact steps in when the window is nearly full, when every answer is at its most expensive.
  Driftless looks at the price instead.
- **`/clear` is cheap, but it forgets.** Driftless writes things down first, then opens the fresh chat for you.

If you already hand off by hand, carefully and on time, the money it saves you is little. What you get is not having to
watch the meter.

## How the 30% was measured

On one person's month of real work, with Opus 5.5 at list prices: 27% to 31% of the whole bill, against chats that are never
reset or compacted. Most of it comes from a few long pieces of work. On a subscription, read it as a share of your usage:
how limits weigh tokens is not published. Every comparison, the weak ones too, is in
[What it saves, and against what](docs/savings.md#what-it-saves-and-against-what).

Part of it comes from [the diet](docs/diet.md): new chats start without the tools and connectors your machine has never used.

## What it leaves alone

- **Your `CLAUDE.md`, memories, rules, agents and skills** are never changed, and never hidden unless you name them.
- **Your data.** No server, no account, no telemetry, no dependencies. It runs as a hook on your machine.
- **Your permissions.** The new chat keeps the permission mode of the old one, except bypass: that becomes "accept edits",
  unless you turn on `carry_bypass`. The rest is in [Safety](docs/safety.md).

To stop it, tell the agent: "stop Driftless" (this project), "stop Driftless everywhere", "turn Driftless back on". Done for the
day? Say so: it writes the handoff and opens nothing. [More on stopping](docs/how-it-works.md#stop-it).

## Other tools, and help wanted

There are adapters for Codex, Cursor, OpenCode, Kilo Code, Amp, Qwen Code, Gemini CLI, Copilot CLI, Devin and Kiro, and the
method alone for any agent that reads `AGENTS.md`. They are written from each tool's documentation and covered by tests, but
**not tried live** (OpenCode once, early on): I only use Claude Code, on Windows.

If you use one of them, [install it](docs/install.md) and open an issue (**New issue → Tried on a tool**). "It worked" is
worth as much as a bug report.

## More

[How it works, in detail](docs/how-it-works.md) · [Install, tool by tool](docs/install.md) ·
[Does it save you anything?](docs/savings.md) · [The diet](docs/diet.md) · [Safety](docs/safety.md) ·
[Changelog](CHANGELOG.md)

`npm test` runs the smoke tests, each hook and command in a throwaway home: no model, no windows
(`DRIFTLESS_DRY_OPEN=1` records the fresh session in `.driftless/dry-open.json` instead of opening it).

MIT. Security problems: see [SECURITY.md](SECURITY.md).
