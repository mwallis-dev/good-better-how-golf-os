# My Golf Game

## Product introduction

An AI-powered practice journal designed to help golfers learn from their
practice, not just measure their performance.

## The problem

Golfers have access to an enormous amount of performance data. Products can
tell us how far we hit the ball, where we lose strokes and how our performance
changes over time.

But I've found very few products that help me understand the effectiveness of
my practice.

After a practice session, I often leave with valuable observations about what
worked, what didn't and what I should try next. Much of that learning is forgotten
before the next session.

## Product hypothesis

What if I could capture these observations with minimal effort, build a body of
knowledge over time and use AI to identify patterns that I would otherwise
miss?

Could this help me make better decisions about what to practise and, ultimately,
how to improve?

This project is my exploration of that idea.

## How it works

```mermaid
flowchart TB
  practise["01 · Practise\nA real-world experience"]
  reflect["02 · Reflect\nCapture a short voice note"]
  patterns["03 · Identify patterns\nAI compares observations over time"]
  knowledge["04 · Build knowledge\nHuman reviews and approves findings"]
  focus["05 · Focus the next session\nMake a more informed practice decision"]

  practise --> reflect --> patterns --> knowledge --> focus
  focus -.-> practise
```

### Capture

Record a voice note immediately after a practice session or round. Answer:

- What was good?
- What could have been better?
- How will I improve it?

Use `$log-reflection` to structure the transcript and save it as a dated
Markdown file in `practice-logs/`. The raw transcript is preserved.

For a round, also reflect on:

- What did I learn?
- What experience do I want to remember?
- What was the one critical decision I made?
- If I could have done one thing differently, what would it be?

### Review

Run `$reflection-brief` once a week—or whenever useful. It summarizes the latest
14 days and compares current observations and intentions with older
reflections.

The brief may recommend exactly one focus derived only from my recorded words
and intentions. It does not introduce technical golf instruction.

### Build knowledge

Dated reflection logs are the ground-truth evidence. Reviewed knowledge
contains user-approved patterns derived only from cited reflection logs.

- One supporting log is an observation.
- Two supporting logs are an emerging signal.
- Three or more supporting logs can become a pattern proposal.
- Nothing is written to `knowledge/` until I explicitly approve the displayed
  proposal.

Approved patterns are stored in `knowledge/patterns.md`. Superseded and retired
patterns remain there as history rather than being deleted.

## Real example

After a range session on **2026-07-24**, a voice note became a dated log in
`practice-logs/2026-07-24-practice.md`. The structured reflection and the raw
transcript live in the same file.

**Good** (excerpt): lag putting stayed inside short-putt range; trial and error
on chips led to a technique to keep; the low-point drill with irons and a
consistent setup with hybrids and woods built confidence for the next day.

**Better:** the session ran over on time; the mini driver did not match the
success of the 3 wood.

**How:** return to the mini driver after the round that week; keep working
hybrid and wood setup.

That single log is evidence, not a pattern. Over many logs, review and approval
steps turn recurring themes into durable knowledge.

## Product design decisions

| Design decision | Why |
| --- | --- |
| Voice-first capture | Reduce the effort required to record an observation. |
| Preserve original reflections | Make AI interpretations traceable to their source. |
| Require repeated evidence | Reduce premature conclusions. |
| Require human approval | Prevent the AI from accumulating inaccurate knowledge without review. |
| Recommend one practice focus | Reduce cognitive load and encourage focused practice. |
| No technical golf instruction | Establish a clear boundary for AI assistance. |
| Markdown-based memory | Keep knowledge portable, transparent and inspectable. |

## Building with AI

This repo is built and maintained with **Cursor agents**, not a separate app
back end. Behaviour is explicit and versioned in the project:

- **`README.md`** — product contract (purpose, scope, workflow).
- **`AGENTS.md`** — behavioural policy: evidence rules, approval gates, and
  how the agent should act as a reflective partner—not a swing coach.
- **`.agents/skills/`** — workflow skills such as `$log-reflection`,
  `$reflection-brief`, and `$commit-local`.

**Memory** stays in plain Markdown:

- `practice-logs/` — dated ground-truth reflections.
- `knowledge/` — user-approved patterns with cited log dates.

The agent reads those files; it does not invent patterns or coaching advice
without cited evidence. Skills must follow the product contract and
`AGENTS.md`; they must not silently expand scope.

## Learning and iteration

_This section is a placeholder. I’ll add notes on what I’m testing, what
changed as I used the system, and open questions from practice and rounds._

## System contract

This README is the product contract: it defines what the system is and what it
does. `AGENTS.md` is the behavioural policy for how Cursor agents should act.
`.agents/skills/` contains the execution instructions for individual workflows.

Skills must follow this product contract and the behavioural policy. If an
execution instruction conflicts with either, update the skill rather than
expanding or changing the product implicitly.