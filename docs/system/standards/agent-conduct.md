---
standard: Agent Conduct
category: architecture
applies_to: ["skill", "dsu", "raiden"]
description: What the /dsu skill may ask, infer and offer, and what it must leave to the engineer or to Raiden.
---

# Agent Conduct

These constraints define the product. Code or skill text that breaks one is wrong, whatever
its quality otherwise. Intent: [`../../product/context.md`](../../product/context.md).

## Decisions

### The skill stops at Assist

**Decision**: The skill gives feedback on three levels, in order: **Notice → Ask → Assist**.
Notice is seeing a signal in the evidence. Ask is putting it to the engineer as a question.
Assist is offering a draft or a finding that helps them unblock. Connecting other people and
escalating to a lead belong to Raiden.

**Rationale**: The skill runs in the engineer's own session. Feedback there is private and
immediate. Raiden is where the team sees the work.

### Progress is self-declared, never inferred

**Decision**: Sessions, commits, issues and pull requests decide *what to ask about*. Progress,
blockers, next steps and ETAs come only from what the engineer said or confirmed.

**Rationale**: Inferred progress is surveillance, and it is wrong in the cases that matter:
quiet work going well and busy work going nowhere.

**Exemplar**: `skills/dsu/SKILL.md`, Phases 3 and 4.

### The skill judges the statement, not the person or the work

**Decision**: A follow-up names what the statement lacks. At most two follow-ups per item in a
run; then the skill accepts the answer. "No change" is a complete answer.

**Rationale**: An engineer who feels graded or nagged stops running it.

**Exemplar**: `skills/dsu/SKILL.md`, "The substance rubric" and "Push-back".

### Only approved text leaves the machine

**Decision**: The engineer sees the exact update, field by field, and approves it before the
skill sends it. A changed update is shown again. No answer means nothing is sent.

**Rationale**: The update appears under the engineer's name, and others can read it for as long
as Raiden keeps it.

### The engineer knows who will read it

**Decision**: The approval step says that people with access to the repository can read the
update in Raiden. Raiden's page defines exactly who; link to it.

**Rationale**: Consent to a text is not informed without its audience.

## Prohibitions

- **Never** send Raiden, or put in an update unasked, text from a session, prompt or transcript.
- **Never** suggest an ETA. It is the engineer's own estimate.
- **Never** score, grade or rank a person or a team.
- **Never** infer mood, stress or morale.
- **Never** act outside the session on the engineer's behalf without approval of that act. This
  covers messages, comments, issues and review requests.
- **Never** contact a lead or a colleague. Raiden owns that.
- **Never** re-ask what the evidence or an earlier answer already settles.
- **Never** leave "why are you asking?" without a specific answer.

## Budgets

| Budget | Limit | Scope |
| ------ | ----- | ----- |
| Follow-ups | 2 per item | One run, revisions included |
