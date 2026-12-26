# The /dsu skill

A Claude Code skill that helps an engineer write their daily stand-up (Wins, Blockers, Risks,
Next Steps) for pasting into Microsoft Teams. Saving updates to Raiden will replace that report
([#49](https://github.com/sameera/ripples/issues/49)). It questions thin answers with the substance
rubric in [`SKILL.md`](SKILL.md#the-substance-rubric).

The engineer declares progress; the skill only asks. Claude sessions and GitHub activity decide
*what to ask about* and never become a statement on their own.

## Install

Requires Claude Code, `gh` (authenticated), Node 22.18+, and optionally the `nexus` CLI.

```bash
mkdir -p ~/.claude/skills
cp -r skills/dsu ~/.claude/skills/dsu
```

## Run

From the Nexus hub folder, with member repos checked out beside it:

```
/dsu
/dsu --since 2026-11-07
```

Without a Nexus workspace, it reads only the current repo.

## Files it reads

It reads `my-tasks.md` from the hub's gitignored `.nexus/tmp/`, if present: your own list, one
task per line — `owner/repo#123`, an issue URL, `#123` (hub repo), or plain text.

It writes no files. Saving reports, carrying next steps into the next day, and fixtures are
deferred to [#46](https://github.com/sameera/ripples/issues/46).
