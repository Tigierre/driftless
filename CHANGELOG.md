# Changelog

## 0.2.1 — 2026-12-31

- **README rewritten**, a third of the length: what you get first, then `audit` on your own history, then the install. The
  details moved, none dropped: the cycle step by step and how to stop Driftless in `docs/how-it-works.md`, trust,
  requirements and limits in `docs/install.md`, every comparison of the saving in `docs/savings.md`.
- **Plugin description** in plain words.
- **Agents launched by a workflow are counted.** Claude Code keeps their transcripts one folder deeper, and `audit` and the
  running count did not look there: a history with workflows showed a larger saving than the real one. The budget inside
  subagents still leaves them alone, now on purpose: a workflow's script takes an agent's reply as finished work.
- **The diet and `audit` work again on a machine with a very long chat.** A transcript past 512 MB could not be read in one
  piece: that error stopped `audit`, and silently left every project without a new diet. Transcripts are now read in
  pieces, and the diet's scan reads one that grew from where it had stopped. A fresh session opened from such a chat keeps
  its permission mode too.
- **Lighter documents to resume from.** The handoff now says what belongs in `DESIGN.md` (decisions in force, constraints,
  bugs solved, mistakes not to repeat) and what does not, and keeps it under 40,000 characters: past that, the detail moves
  whole to one page per topic in `docs/`, at most two sections a handoff, nothing deleted. A wiki or other knowledge the
  project builds stays whole in its own files. The Resume point names the files the next step needs and stays under 3,000
  characters, what session start hands over; Driftless measures the sizes and gives them to the agent. A document that is
  cut at session start says from which line to go on, so a fresh session does not read it again from the top.
- **A section moved to its page is moved, not rewritten.** The handoff agent only names the section, the page and the
  conclusions that stay; when the handoff ends Driftless moves the text, character for character, checks that the page holds
  it, and says what it moved. A section it cannot move (no such title, two with the same one, a page behind a link, one
  of the three documents or a `CLAUDE.md`) stays where it is, and the next handoff is told why.

## 0.2.0 — 2026-11-22

- **Documents already there:** `init` in a folder that already holds a goal or vision, a design doc or spec, a logbook
  or handoff notes analyses them first (by name and by what they hold; never `CLAUDE.md`, `AGENTS.md` or a README),
  creates only the missing ones and writes over none. Until the user chooses, Driftless works with each one as it is,
  and every session start asks: keep it (`docs <folder> keep <part> <file>`), rewrite it from scratch with the template
  (`rewrite`, the old text saved in `.driftless/replaced/`), or use a new one (`new`). A session started in such a folder
  suggests making it the project.
- **Cap in three cuts:** `cap 260k|340k|400k` (or `cap auto`) chooses where the handoff comes in a project; the agent
  offers it when a project is created. No cap goes past 400,000 tokens: not `token_cap`, not `cap_percent` of a 1M
  window, not the plugin's setting (now at most 400000).
- **README:** a shorter opening (three points and the install commands) under an animation of the handoff, drawn from
  Driftless' real messages (`docs/handoff.gif`).
- **`npx github:Tigierre/driftless audit`:** see what Driftless would have saved on your own Claude Code history
  without installing the plugin (`package.json` gains a `bin`).
- **README:** a first line that says what it saves, and a "Why not `/compact`?" section.

## 0.1.0 — 2026-11-18

First public release.

- **Hands off by itself.** Driftless keeps the account of what carrying the context costs and, when a fresh start costs
  less (or at a cap you set, in tokens or as a share of the window), asks the agent to write the handoff into the
  project's documents. Then it opens a fresh session in the project, where you were working: a new tab of the Claude
  Code panel in VS Code, the desktop app, or a new terminal window. No compaction, no `/clear`, nothing to type.
- **Three documents with distinct jobs:** `NORTHSTAR.md` (the goal, changed only by you), `DESIGN.md` (durable source of
  truth, by topic) and `LOGBOOK.md` (last three tasks in detail, older ones one line each, and the resume point).
- **One driver per project:** a baton keeps two live sessions from steering the same project.
- **Status line** in Claude Code: context, cache time left and the saving so far, so you never need `/context`.
- **The diet:** sessions start without the tools, connectors and listings this machine has never used. Your
  `CLAUDE.md`, memories, rules, agents and skills are never touched.
- **`audit`** replays your own Claude Code history under each policy at today's prices, locally, spending no tokens.
  On the author's month of work: 27% to 31% off the whole bill, subagents included. The 50% goal is not reached.
- **Adapters** for Codex, Cursor, OpenCode, Kilo Code, Amp, Qwen Code, Gemini CLI, Copilot CLI, Devin and Kiro, and the
  method alone for any agent that reads `AGENTS.md`. Only Claude Code is tried live: help wanted.
- **Safety:** state files carry a seal only your machine can make; a project's config can make the fresh session stricter,
  never looser; bypass is carried into the fresh session only if you turn on `carry_bypass`; programs are started without
  a shell. No dependencies, no server, nothing sent anywhere.
- **Tests** on Linux, macOS and Windows, Node 20 and 22, at every push.
