---
name: calibration-ledger
description: Build and maintain a durable calibration record for a codebase, using primary evidence from version control rather than self-reported memory — reverted commits, hotfixes that followed a merge close behind, and claims that didn't hold up. Produces a ledger file future sessions read before acting, functioning as an external track record an agent cannot otherwise carry between sessions. Use periodically, after an incident, before a retrospective, when setting up a new repository's agent instructions, or whenever asked what's gone wrong before in an area, what mistakes keep repeating, or how much to trust a part of the codebase.
compatibility: Requires shell access to run version-control commands (e.g. git log, git diff, git blame) and read/write access to a ledger file in the repository.
metadata:
  category: retrospective
---

# Calibration Ledger

## Why this exists

An agent has no track record by default — nothing about being wrong carries across sessions,
so every session starts at the same confidence regardless of how often a given class of claim
has failed before in this exact codebase. Written notes don't produce the felt experience of
having been burned, but they do externalize the record into something a future session can
actually read before repeating the mistake. That's what this skill builds.

## Where the ledger lives

Default to `CALIBRATION.md` at the repository root, unless the project already has an
established notes or memory file — reuse that instead of creating a second one. State which
file you're using before writing to it.

## Process

1. **Pull primary evidence, not memory.** Use version control directly:
   - Recent commit history (`git log`) for the area under review.
   - Candidates for "confidently wrong" moments: commits whose message contains `revert`, `fix`,
     `hotfix`, or `undo`, especially where the fix lands within days of the commit it's fixing.
   - `git blame` / `git log -p` on the specific lines that changed, to see what the original
     claim or assumption actually was, not what it's remembered as.
   - Any existing ledger entries, so you don't duplicate a finding already recorded.

2. **No evidence, no entry.** Only write a ledger entry when the commit history directly
   supports it. A plausible-sounding but uncited "this area tends to have bugs" is a guess, not
   a calibration record, and it pollutes the one thing this file is supposed to be reliable
   about.

3. **For each real finding, capture:**
   - What was believed or claimed at the time (from the commit message or the diff itself).
   - What the evidence shows actually happened (the follow-up fix, the revert, the incident).
   - The mechanism of discovery — how the gap between belief and reality was found, not just
     that it was found.
   - The resulting rule or check, if any, that would have caught it — this is what future
     sessions actually use.

4. **Append, don't rewrite.** The ledger is a growing record. Add new entries; don't edit past
   ones except to fix factual errors. The value is in the accumulation.

5. **Before starting new work in an area with existing entries**, read them first and treat
   `references/read-before-work.md`'s question as a literal pre-work check: *what has this
   codebase been confidently wrong about here before, and how was it found?*

## Deciding how much digging a finding is worth

Not every revert is worth a full entry. Use `references/calibration-triggers.md` to decide where
to spend the effort: silent-failure areas, one-way changes, and load-bearing assumptions are
worth the full write-up; a typo fix reverted five minutes later isn't.

## Output format

```
## <date> — <area or file>
**Believed:** <what the commit/diff assumed, in the author's terms>
**Evidence:** <what actually happened — commit hash, revert, incident, with citation>
**Discovered via:** <the mechanism — code review, incident, test failure, user report>
**Rule going forward:** <the specific, checkable thing a future session should do differently>
```
