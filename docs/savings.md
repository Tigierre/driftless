# Does it save you anything? Ask your own history

[← Back to the README](../README.md)

In Claude Code, ask the agent: "does Driftless pay off here?", or "on all my projects?". Without installing anything, in the
project's folder (Node.js 20+; from a clone, `node <clone>/scripts/driftless.mjs audit` does the same):

```
npx github:Tigierre/driftless audit           # this project (Claude Code transcripts)
npx github:Tigierre/driftless audit --all     # every project on this machine
```

`audit` replays your sessions under each policy at today's list prices and tells you what each would have cost, with a
95% interval (paired bootstrap), where the money goes (tool results, tool inputs, session start, thinking, text, prompts; main
thread and subagents apart, Bash alone), which subagents ran past 300,000 tokens, how few pieces of work make the saving,
and which cache lifetime suits your pauses. It warns you when more than 5% of the spend does not add up. It spends no
tokens and sends nothing anywhere. **On short sessions it will tell you Driftless does not save money**: on the author's
history the gain is about 0% under 100 requests and about a third above that.

The table in [What it saves, and against what](#what-it-saves-and-against-what) is this replay on the author's history. With little history your own figure can
land anywhere from near zero to a third: `audit` tells you yours.

**You don't have to ask.** In Claude Code, each session that ends is added to `.driftless/savings.json` with the same code as the
replay: real spend and handoffs against the same work with no fresh start and no diet. When the saving reaches $0.10, one line at session
start says it. The first figure above zero needs a fresh start to compare with. It leaves out the gain from the limit on command
output, so it errs low. These are list prices: on a subscription read them as usage, whose exact weights are not published.

Before there is anything to count, your past work says what to expect: once a week, session start launches `audit --all --refresh`,
a short background process that runs on this machine and writes only `~/.driftless/history.json`. One line shows the result at most once
a day, with at least 5 pieces of work and only if the saving is beyond doubt.

## What it saves, and against what

Read each percentage against what it compares. The "before" is **never resetting**: each piece of work carried in one session
until it is done, with no handoff, no `/clear` and no compaction, on a 1M-token window (how the author works). On a 200k window
native compaction would step in first, so your "before" may cost less than this one. All figures come from one machine, one
person, one month, Opus 5.5, at list prices.

| Against | What | Saving |
|---|---|---|
| never resetting | everything built today: rule, size guards, diet, command output limit (replayed on 73 pieces of work, with the handoff priced at what 17 measured handoffs cost and the re-reads after a cut output counted; the lighter start estimated, quality not measured) | **27.0% to 31.3% of the whole bill** (29.5% in the middle) |
| never resetting | the rule alone, main thread (`audit --all`, run later on a larger history: 97 pieces of work) | 30.1% (95% interval 18.2% to 43.6%) |
| never resetting | the rule alone, whole bill with subagents | 19.3% |
| the same author's careful manual handoffs | the rule, main thread | 3.5%: the value is not having to watch a meter |
| short work, under 100 requests | the rule | about 0% |

Ten long pieces of work out of 73 make 85% of the saving; without them the rule saves about 10%. Your history is not the
author's: `audit` replays yours.

**An early goal was 50% off the whole bill, subagents included, at the same model: it was studied and is out of reach.** What is
built today gives the 27% to 31% above, and no lever left at the same model is worth a release.
