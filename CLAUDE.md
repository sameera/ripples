# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project Overview

Ripples is an open-source agent skill, `/dsu`. It interviews an engineer about their day in
their own local AI harness, and saves the updates they approve to
[Raiden](https://github.com/sameera/raiden). Raiden stores the updates and shows them to the team.

See [`docs/product/context.md`](docs/product/context.md) for personas, anti-goals, metrics and
the boundary with Raiden.

**Ripples has no backend.** The earlier plans (the v1 web app, then a Strands agent on Amazon
Bedrock AgentCore) are dropped. Older issues, `docs/product/roadmap-mvp.md` and
`.nexus/discovery/` still describe them; do not carry their assumptions forward.

## Architecture

- `skills/dsu/SKILL.md` — the interview: evidence, questions, substance rubric, follow-ups.
- `skills/dsu/scripts/*.ts` — helper scripts, run directly by Node.
- `/dsu` in Claude Code runs the skill. `dsu` in a terminal will open Claude Code with `/dsu`
  already running; it is not built yet.
- Updates will go to Raiden's `POST /updates`. Today the skill still builds a Teams report and
  sends nothing. [#49](https://github.com/sameera/ripples/issues/49) replaces that.
- Features are GitHub issues of type `Feature` (`.nexus/config/settings.yml` sets
  `github.features: types`), one per folder under `docs/features/`. An epic or stub names its
  feature issue in its own body; list one with `nexus feature-issue epics --feature <N>` rather
  than reading a README's epic list.

## Development

Requires Claude Code, `gh` (signed in) and Node 22.18+. There is no package to install, no
build and no test runner yet.

```bash
mkdir -p ~/.claude/skills
cp -r skills/dsu ~/.claude/skills/dsu
```

Then run `/dsu` in Claude Code. If `~/.claude/skills/dsu` already exists, remove it before
copying, or the copy lands inside it.

## Technical Patterns and Standards

- **[Technology Stack](docs/system/stack.md)** — what is decided and what is still open. Read
  "Open" before assuming distribution, token storage or a test runner.
- **[Agent Conduct](docs/system/standards/agent-conduct.md)** — what the skill may ask, infer
  and offer. Code or skill text that violates it is wrong regardless of quality.
- **[Raiden Client](docs/system/standards/raiden-client.md)** — how the skill signs in and
  saves. Read before touching anything that calls Raiden.

## Code Style

- Double quotes for strings.
- 4-space indentation, spaces not tabs.
- TypeScript with explicit type annotations, except for long generics that add no clarity.
- Explicit semicolons; do not rely on automatic semicolon insertion.
- No AI generation notices or attribution comments in generated code.

## In-flight decision stubs

When you make a non-obvious implementation choice — you picked between viable approaches —
append a stub to your per-user scratch inside the epic's queue entry, **at the moment of
choosing**, not later:

```
.nexus/queue/epic-<epic-issue-number>/<your-username>/decisions-<branch>.md
```

- `<epic-issue-number>` — the GitHub issue number of the epic your story belongs to.
- `<your-username>` — your GitHub login (`gh api user --jq .login`; fall back to a slug of
  `git config user.name`).
- `<branch>` — current branch with `/` → `-`. Append-only; one file per branch.

```markdown
## <date> — <short decision title>
- **Choice:** <what was chosen>
- **Why:** <one sentence>
- **Refuted alternative:** <the viable option not taken, or "none">
```

**Resolving `<epic-issue-number>`** — do this silently; a stub in the wrong folder is worse
than none. Find your story issue (the number in the branch name, or the issue the open PR
closes), `gh` its **parent epic issue**, and take that number; else **write nothing**.
Resolution is issue-only — never look for a queue entry, an `epic.md`, or a matching
directory name: the entry is born at close, at this same `epic-<epic-issue-number>` directory.

This scratch is committed — ordinary commits carry it through the PR. It is a pre-checkpoint
hint the lead-run stages (hld, analyze, close) mine and verify against the diff, never
load-bearing; the distiller deletes the whole entry post-merge, so never link these paths.
Working notes go beside it as `notes-<branch>.md`. Obvious choices get no stub.
