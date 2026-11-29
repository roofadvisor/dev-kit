---
name: decide
description: Settle a decision without stopping for a person — prototype each candidate answer on a cheaper capable model, review the prototypes, pick one, record it, and carry on. Use whenever work is about to stop on a question for the owner ("which approach?", "A or B?", "should I…?", "waiting on your answer"), before asking it. Hard-gated acts (spend, production, secrets, deletion, messages to real people, reversing an owner ruling) still go to the owner, but arrive with the prototypes and a recommendation.
---

# Decide

A question to the owner stops the work until a person reads it. Most such questions are
reversible choices the session can settle itself, if it looks at real candidates instead of
guessing. This skill replaces the human call with a prototype round.

## 1 · Sort the decision

**Hard gate — the owner still decides.** Any decision whose answer would, by itself:

- spend money or start a paid or metered service
- promote, deploy or switch something on in production
- rotate, create, reveal or move a secret or credential
- delete data, force-push, or do anything that cannot be undone
- send a message, document or charge to a real customer or outside party
- weaken authentication, permissions or who can see what
- rewrite or drop live data (a migration that is not purely additive)
- reverse or narrow something the owner has already ruled
- break a rule in the project's `CLAUDE.md` or `.claude/rules/`

The project's own instructions may add gates; they never remove these. For a hard gate, run
steps 2 and 3 anyway — **against mocks, fixtures or a dry run only; a prototype never performs
the gated act** — then ask once, covering every round: the options as built, what each showed,
your recommendation. Carry on with everything that does not depend on the answer.

**Everything else is delegable** — design shape, naming, which of two implementations, a
default value, test strategy, order of work, how to read an ambiguous spec. Decide it here.

When unsure which side a decision falls on, ask: *if this is wrong, is undoing it a commit, or
an apology?* A commit is delegable.

## 2 · Prototype the candidates

1. Write the decision as one question and name **two to four** real candidates. One candidate
   is an assumption, not a decision; "do nothing" or "the spec as written" is often one of them.
2. Write the test before the prototypes: three to five criteria the winner must meet, taken
   from the spec, the project's rules and the owner's standing rulings. Fix them now so the
   result cannot choose them.
3. Spawn one `dev-kit:option-prototyper` agent (`subagent_type`) per candidate, all in one message so they run
   together, each in its own worktree (`isolation: "worktree"`). The agent runs on Sonnet.
   Each brief carries: the question, the one candidate it builds, the criteria, the files to
   read, the limits below, and the depth — the smallest thing that shows the candidate working or failing. A
   failing test made to pass, one screen rendered, one door with its refusal, a page of the
   spec rewritten. Not the feature.
4. Every brief repeats the limits: stay inside the worktree, read no `.env` or secret, call
   no host that is not local, and never merge, push, deploy, spend or message anyone.
5. Prototype branches are never merged. Re-apply the winner's change to the task branch
   yourself (a cherry-pick or its diff), sized to the task; the worktrees are thrown away.

Skip the agents only when a candidate can be settled by a read or one command; then do that
inline and say so in the record.

## 3 · Review and decide

Read each prototype's diff and evidence yourself; a prototyper's summary is a claim, not proof.
Score every candidate against the criteria from step 2. Then:

- **One clear winner** — take it.
- **A tie on the criteria** — take the one that is cheapest to reverse.
- **Every candidate fails a criterion** — the question was wrong. Reframe once and run one
  more round. If that also fails, this is the one case that goes to the owner, with both
  rounds attached.

Never pick a candidate that was not prototyped, and never average two into a third without
prototyping the third.

## 4 · Record it and carry on

Write the decision where the next reader will meet it, in the same change as the work:

- In the spec or plan line it settles, tagged `[builder's decision YYYY-MM-DD — owner to overrule]`.
- One row appended to `docs/decisions/builder-decisions.md` (create it with this header if absent):

  ```
  | Date | Decision | Chosen | Lost, and why | Reverse by | Where |
  |---|---|---|---|---|---|
  ```

  *Reverse by* says what undoing costs (a revert of which commit, a setting, a migration).
  *Where* links the spec line or PR.

A choice that would cost more than a day to reverse also gets an ADR (`decision-record`), with
`Status: Accepted (builder's decision — owner to overrule)`.

Then continue the task. Mention the decision in one line in the next report to the owner; do
not end the turn on it and do not ask for confirmation.

## What this is not

- Not a way round a hook, a failing verify, a review finding or a refused permission. Those
  are answers, not open questions.
- Not a licence to widen scope: the winner is built to the task's size, not the prototype's
  ambition.
- Not final. The owner overrules by saying so; the row in `builder-decisions.md` is how they
  find what to overrule, and *Reverse by* is how it gets undone.
