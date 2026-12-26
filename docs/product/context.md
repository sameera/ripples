---
product: Ripples
version: 2.0.0
last_updated: 2026-12-26
stage: pre-launch (early version; pivoted to Raiden)
---

# Product Context

Canonical product context for Ripples. Epics reference these personas rather than repeating
them. Technical context: [`../system/stack.md`](../system/stack.md). Binding conduct rules:
[`../system/standards/agent-conduct.md`](../system/standards/agent-conduct.md).

## Product Overview

Ripples is an open-source agent skill, `/dsu`, that interviews an engineer about their day and
saves the updates they approve to [Raiden](https://github.com/sameera/raiden).

- **Category**: developer tool; a companion to Raiden.
- **Users**: engineers on teams that plan in GitHub Projects and use Raiden.
- **Problem**: daily updates are thin ("still working on it"), and they get lost in chat.
- **How it runs**: in the engineer's own AI harness, on their own machine. They run `/dsu` in
  the harness, or `dsu` in a terminal, which opens the harness with `/dsu` running.
- **Boundary with Raiden**: Ripples asks. Raiden stores, shows and escalates.

## Vision & Strategy

**An update that says something real, in the engineer's own words, in about a minute.**

The earlier vision, an AI Scrum Master that notices stalls and acts on them, moves to Raiden.
Ripples keeps the part that helps the engineer in the moment:

| Level | Owner | What happens |
| --- | --- | --- |
| Notice | Ripples | Sees a signal in the evidence, such as a pull request with no review |
| Ask | Ripples | Puts it to the engineer as a question |
| Assist | Ripples | Offers a draft or finding that helps unblock the work |
| Connect, Escalate | Raiden | Brings in other people |

Raiden shows the team what moved. It does not connect or escalate today.

**Motion**: open source. Ripples needs a Raiden the team hosts itself.

## Anti-goals

- **No backend.** Ripples stores no updates and hosts nothing.
- **No other output.** No Teams report, chat post or GitHub comment. Raiden is the only one.
- **No team view.** Showing updates to a lead is Raiden's job.
- **No contact with anyone but the engineer.** No connecting, escalating or reminding.
- **No progress inferred from activity.** Evidence prompts questions only.
- **No performance tool.** Never evaluates a person, assigns work or ranks anyone.
- **No emotion inference.** No mood, stress or morale.

## Personas

### Primary: the engineer reporting

Owns stories, works with an AI harness most of the day, and runs `/dsu` once a day.

- **Job to be done**: tell the team where the work is, without writing a status report.
- **Pains**: stand-up theater; reconstructing yesterday from memory; being asked the same
  question every day; feeling judged for a slow day.
- **What good looks like**: the skill already knows what they touched, asks short and specific
  questions, and saves only what they approved.
- **Failure mode**: they stop running it, or accept every suggestion unread. Both are the
  product failing, not the engineer.

### Secondary: the lead reading in Raiden

Reads updates on Raiden's Active Sprint page and in an issue's history. Never uses Ripples.

- **Job to be done**: know which work moved, which is blocked, and whether dates are slipping.
- **Pains**: updates that say nothing; asking each person in turn.
- **What good looks like**: each epic carries a current update that needs no follow-up question.

## Domain & Industry Context

- Work is planned as GitHub issues: epics with story sub-issues, often through Nexus.
- Raiden asks for updates on epics. An engineer works on stories. Ripples bridges the two.
- Engineers already work in AI harnesses, so evidence of the day is on their machine. It is
  also private, which is why it never leaves the machine unapproved.

## Industry Benchmarks

| Metric | Benchmark | Why it matters |
| --- | --- | --- |
| Stand-up tool reply rate | Falls after the first weeks <!-- TODO: verify with real use --> | The north star is designed to detect this |

## Regulatory & Compliance

| Area | Requirement | Applies when |
| --- | --- | --- |
| EU AI Act | Stay out of high-risk employment uses: no evaluating people, no assigning work. Emotion inference at work is prohibited. | A deploying team has EU-based workers |
| GDPR | Updates are personal data held in the team's Raiden. Retention, export and erasure are Raiden's and the team's to provide. Ripples sends only approved text. | A deploying team has EU or UK workers |
| Worker consultation | Some EU employers must consult a works council first. Raiden's readers can see when each update arrived. | The employer has a works council |

## Competitive Landscape

| Competitor | What they do | Where Ripples differs |
| --- | --- | --- |
| Geekbot, Standuply, DailyBot | Scheduled questions in chat, then summaries | Fixed questions; no knowledge of the day's work |
| AI summaries of commits and pull requests | Write the update from activity | The engineer declares progress; activity only prompts questions |

**Table stakes**: quick to answer, linked to the tracker, a history the team can read.
**Ripples' claim**: it questions thin answers, and it knows what to ask about.

## Success Metrics

**North star: sustained voluntary use.** The share of working days on which an engineer
saves at least one update, week over week, with nobody required to.
<!-- Inferred: the old "voluntary reply rate", restated for a tool the engineer starts. -->

- **Substance**: share of saved updates that pass the substance rubric within two follow-ups.
- **Time**: median length of a run. <!-- TODO: set a target from real use -->
- **Fidelity**: every saved update matches the approved text, character for character.

Ripples collects no usage data. Saves can be counted in Raiden; the rest needs feedback from engineers.

**Impact thresholds** (share of engineers using it): High > 20%, Medium 5–20%, Low < 5%.
**Effort justified**: High up to 4 weeks, Medium up to 2 weeks, Low under 1 week.

## Product Principles

1. **The engineer declares; the skill asks.**
2. **Nothing leaves the machine unapproved.**
3. **Feedback is private and immediate.** The engineer hears it before the team sees anything.
4. **Raiden owns the record.** When a feature needs stored or shared data, it belongs there.
5. **A conversation, not a form.** Better data is not worth a worse conversation.
6. **Work-anchored.** Updates attach to issues, not to people.

## Company Scale

- **Stage**: pre-launch. An early version of the skill exists and does not yet save to Raiden.
- **Users**: no team yet. <!-- TODO: verify first team -->
- **Team**: solo or very small.
- **Blocker for team use**: [sameera/raiden#379](https://github.com/sameera/raiden/issues/379),
  proving Raiden's terminal sign-in against real GitHub.

**Scoping advice**: assume MVP. One harness, one Raiden per engineer, no migration, no
backward compatibility. Prefer finishing the Raiden save over adding evidence sources.
