---
name: anti-pattern-review
description: Review a diff, pull request, or agent session transcript for behaviors that read as competence but aren't — confident answers with no stated uncertainty, superstitious fixes, speculative generality, tests that assert on mocks, documentation standing in for simplification, and performative agreement. Must run from a separate session or agent than the one that produced the work under review, never as a self-check in the same context. Use whenever a diff, PR, or agent's work needs a second pass before merging or trusting it — including requests like "review this PR," "audit this session," "sanity-check what the agent did," or "is this actually correct or does it just look finished," not only when anti-patterns are named explicitly.
metadata:
  category: diagnostic
---

# Anti-Pattern Review

## Before anything else: check who's asking

If the session invoking this skill is the same one that produced the work under review, stop and
say so. Reviewing your own output in the same context that produced it checks the work against
the same model that generated the mistakes — the errors are invisible by construction. This skill
only produces a real signal from a separate pass, in a different session or a different agent.

## What to review

A diff, a pull request, or a full agent session transcript (not just the final diff — the
back-and-forth is where several of these patterns actually show up).

## Process

1. Read the full material once before flagging anything — pattern-matching on the first
   suspicious line produces false positives.
2. For each candidate anti-pattern in `references/anti-patterns.md`, check for its specific
   **tell** (each entry names one). Don't flag on vibes; flag on the tell.
3. If reviewing AI-authored work, weight the check list in `references/agent-prone.md` first —
   these are the patterns most likely to be present and easiest to catch mechanically.
4. Cite evidence for every finding: the exact line, commit, or quote. A finding with no citation
   is a guess, not a review comment.
5. Phrase every finding as a question about the pattern, not an accusation about the author. "Does
   this interface have a second implementation coming?" gets a useful answer. "You did speculative
   generality" gets defensiveness.
6. Note the fix-ownership tag from the reference file when relevant — some of these are
   individually fixable, some need a process or incentive change, and telling someone to
   individually stop a system-rewarded behavior is asking them to eat a cost alone.

## Output format

For each finding:

```
Pattern: <name>
Evidence: <file:line or quote>
Why it matters here: <one sentence, concrete consequence — not the general definition>
Question for the author: <framed as a question, not a verdict>
Fix-ownership: individual | system | both
```

Do not pad the list to look thorough. Zero findings is a valid, useful result — say so plainly
and don't manufacture nitpicks to justify the pass. Fifteen comments on naming with nothing about
a missing ownership check on the new endpoint is itself the nitpick-review anti-pattern.
