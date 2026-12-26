# 🌊 Ripples

**A daily update that says something real.**

Ripples is an open-source agent skill, `/dsu`, for engineers. It interviews you about your day
in your own AI harness, then saves the updates you approve to
[Raiden](https://github.com/sameera/raiden), where your team can see them.

> **Status: early version.** The interview works today and produces a report you paste into Microsoft
> Teams. Saving to Raiden is being built in
> [#49](https://github.com/sameera/ripples/issues/49) and will replace that report. The `dsu`
> terminal command is planned.

## Why

"Still working on it" tells a team nothing. "The migration runs end to end on staging" does.
Most daily updates are the first kind, and they disappear into chat.

Ripples asks the question a good colleague would ask: what is true now that wasn't yesterday?

## How it works

1. **It looks at your day.** It reads your Claude Code sessions, assigned issues and pull
   requests to decide what to ask about.
2. **It asks.** You say what changed, what is stuck and what comes next. If an answer says
   nothing the team can use, it asks a specific follow-up, at most twice per item.
3. **It helps.** When it notices something, such as a pull request with no review, it asks you
   about it.
4. **You approve.** Nothing is saved until you have seen the exact text. *(planned, #49)*
5. **Raiden keeps it.** Your team reads the update on the epic it belongs to. *(planned, #49)*

## Ripples and Raiden

| | Ripples | Raiden |
| --- | --- | --- |
| Runs | In your harness, on your machine | On a backend your team hosts |
| Talks to | You | Your team |
| Does | Asks and helps you unblock | Stores and shows updates |

Ripples has no backend and stores no updates.

## What it will not do

- Decide that you made progress. You say so, or it isn't in the update.
- Send your session text to Raiden.
- Score, rank or compare people.
- Guess your mood.
- Message your lead or your colleagues.

Your harness's model does read the evidence, under whatever terms you already use it.

## Try it

You need Claude Code, the GitHub command-line tool (`gh`, signed in) and Node 22.18 or later.

```bash
git clone https://github.com/sameera/ripples.git
cd ripples
mkdir -p ~/.claude/skills
cp -r skills/dsu ~/.claude/skills/dsu
```

Then run `/dsu` in Claude Code, from the repository you work in. See
[`skills/dsu/README.md`](skills/dsu/README.md) for options.

## Learn more

- [Product context](docs/product/context.md): who it is for, and what it will not become
- [Technology stack](docs/system/stack.md): what is decided and what is open
- [Agent conduct](docs/system/standards/agent-conduct.md): the rules the skill follows

Feedback, issues and contributions are welcome.
