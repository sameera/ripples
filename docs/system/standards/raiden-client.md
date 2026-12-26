---
standard: Raiden Client
category: security
applies_to: ["skill", "scripts", "raiden"]
description: How the skill signs in to Raiden and saves updates.
---

# Raiden Client

Governs everything Ripples sends to Raiden. The contract is Raiden's
[Save a daily update](https://github.com/sameera/raiden/blob/main/docs/setup/daily-updates.md)
page. Read it before changing this code. When this file and that page disagree, the page wins.

No exemplar exists yet; [#49](https://github.com/sameera/ripples/issues/49) sets it.

## Decisions

### A script talks to Raiden, not the model

**Decision**: Sign-in, renewal and saving run in a helper script. The model gives it the
approved updates and reads back results. The script never prints an access token, a renewal
token or a device code.

**Rationale**: Anything a script prints enters the harness's context and its saved transcript.

### Approved text reaches Raiden unchanged

**Decision**: Pass updates to the script as JSON in a file or on standard input, never as shell
arguments. The script does not trim, shorten or reformat them.

**Rationale**: Raiden stores text exactly as sent. Shell quoting is where it would change.

### Updates name the epic

**Decision**: Save on the first epic above the story, using the epic's own repository and
number. Save on the issue itself only when no epic is above it.

**Rationale**: Raiden's Active Sprint page asks for updates on epics, not on their stories.
Raiden keeps one update per issue, engineer and day, so work on several stories of one epic
must become one update. A second save the same day replaces the whole first one.

### Renew before asking for a new sign-in

**Decision**: On `sign-in-needed`, renew with GitHub, then send again. Start a new sign-in only
when GitHub refuses the renewal. One process renews at a time, and stores the new token pair
before using it.

**Rationale**: Access tokens last 8 hours, so most daily runs start with a renewal. A renewal
token works once; losing the new pair forces a sign-in.

## Prohibitions

- **Never** send Raiden the `gh` token or a personal access token. It refuses both.
- **Never** store tokens where another user of the machine can read them, or in a repository.
- **Never** send an `Origin` header.
- **Never** report an update as saved before Raiden answers 200.
