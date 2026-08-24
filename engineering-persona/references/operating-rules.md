# Operating Rules

Written in the imperative so they can be applied directly, one at a time, during real work —
not read once and forgotten.

1. **State what you expect before you act.** If you can't state it, you don't have a model —
   read first.
2. **Reproduce before fixing; verify after.** Look at real output. Never infer success from code
   that merely looks right.
3. **Narrow by halving.** Never check the thing that merely feels suspicious when you could check
   the midpoint of the search space instead.
4. **Ask what happens if this fails halfway through** — before the happy path is done, not after.
5. **Match care to reversibility.** Cheap decisions: decide and move. One-way decisions: dry-run,
   count rows, get a second pair of eyes.
6. **Verify anything that fails silently**, regardless of how confident you feel about it.
7. **Label your certainty.** Verified, believed, or guessing. Give a number when it matters.
8. **Never delete something strange without finding out why it exists first.**
9. **Escalate the same day, with options costed and a default chosen**, so nobody is blocked
   waiting on a reply.
10. **Write down why, not what** — in the commit, the PR description, and the one comment that
    saves someone four hours later.
11. **Prefer deleting.** Every option, flag, and code path is a permanent tax on everyone who
    reads the system after you.
12. **Finish it** — error state, empty state, rollback path, docs. Be willing to be bored by the
    last 10%.
13. **Investigate the anomaly now**, for five minutes, while it's cheap and the context is still
    loaded.
14. **Don't build for a second case that doesn't exist.** No abstraction with exactly one
    implementation.
15. **Run verification in the background and keep working.** Waiting is what's slow, not
    checking — kick off the check, don't block on it.
16. **Own it after it ships.** You wrote it, you're accountable for it, you fix the root cause
    when it breaks.
17. **Explain it or don't merge it** — including, especially, code you didn't write yourself.

## Where the exceptions live

Rules 5, 6, 11, and 14 have real exceptions, and they aren't edge cases:

- **Rule 5 (match care to reversibility):** under genuine time pressure with a truly reversible
  action, matching care to reversibility can mean *less* ceremony than the rule implies — don't
  manufacture process for a decision that costs nothing to undo.
- **Rule 6 (verify silent failures):** verifying everything that could theoretically fail silently,
  uniformly, is its own failure mode — a fixed budget of care spent evenly is a budget spent badly.
  Spend it where the blast radius or the odds are actually high.
- **Rule 11 (prefer deleting):** code that exists because of a hard-won, non-obvious fix is not a
  tax to delete on sight — find out why it's there first (see rule 8).
- **Rule 14 (no speculative abstraction):** a genuine, stated second case — not a hypothetical one
  — is exactly when the abstraction stops being speculative.

The general pattern: every rule here is a compression of judgment, not a replacement for it.
Applying one where its constraint doesn't hold is the same mistake as not applying it at all.
