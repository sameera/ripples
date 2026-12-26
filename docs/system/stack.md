---
stack: Primary Technology Stack
version: 3.0.0
last_updated: 2026-12-26
---

# Technology Stack

Ripples is an agent skill, `/dsu`, that runs inside the engineer's own local AI harness.
It has no backend, no database, no hosted service and no model configuration of its own.
Approved updates go to [Raiden](https://github.com/sameera/raiden), which stores and shows them.

Version 3 replaces the earlier plan: Strands Agents, Amazon Bedrock, AgentCore, Fastify,
htmx, PostgreSQL and EventBridge are all dropped. Issues and discovery notes written before
2026-12-26 may still name them.

Only "Decided" is settled. Do not assume an answer to anything under "Open".

## Decided

### Skill

- **Form**: a `SKILL.md` procedure plus helper scripts beside it.
- **Harness**: Claude Code only. The harness supplies the model, its credentials and tool
  permissions. Ripples names no model.
- **Harness-specific code**: finding and reading session files, and the launch command. Keep
  both out of the interview logic, so a second harness can be added later.

### Terminal command

- **`dsu` is a thin launcher.** It opens the harness's own interactive terminal UI with `/dsu`
  already submitted, and passes its arguments through.
- **Refuted**: a custom TUI that drives a headless harness. It would need its own screens for
  every question the skill can ask.

### Helper scripts

- **Language**: TypeScript on Node.js 22.18+, run directly through Node's type stripping.
- **Dependencies**: none today; `node:` modules only.
- **Exemplar**: `skills/dsu/scripts/digest-sessions.ts`.

### External interfaces

- **Raiden**: HTTPS JSON, `POST /updates`. The contract is Raiden's published page,
  [`docs/setup/daily-updates.md`](https://github.com/sameera/raiden/blob/main/docs/setup/daily-updates.md).
  Raiden owns it; do not restate its fields or refusals here.
- **Sign-in**: GitHub device flow, through the team's Raiden App for terminals.
- **GitHub evidence**: the `gh` command-line tool, signed in as the engineer. Raiden refuses
  `gh`'s own token, so the two sign-ins are separate.
- **Workspace**: the `nexus` CLI finds member repositories. It is optional; without it the
  skill reads the current repository only.

## Current state

The skill in `skills/dsu/` still builds a Teams report and sends nothing to Raiden. The
Raiden save is planned in [#49](https://github.com/sameera/ripples/issues/49). The `dsu`
launcher does not exist yet.

## Open

- **Distribution**: copying the folder (today), a Claude Code plugin, or an npm package. Node
  does not strip types under `node_modules`, so an npm package needs a build step.
- **Where the sign-in is stored** on the engineer's machine.
- **Yesterday's next step**: Raiden offers a terminal tool no way to read updates back. Either
  the skill keeps a local copy or Raiden adds a read.
- **Testing**: no test runner, and no evaluation method for the interview.
