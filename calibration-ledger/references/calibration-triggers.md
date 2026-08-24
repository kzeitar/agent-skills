# Deciding What's Worth a Ledger Entry

Verify — and write up — in proportion to (cost of being wrong) × (probability you're wrong),
discounted by the cost of checking. Spending equal effort on every revert produces a ledger
nobody reads because most of it is noise.

## Worth the full write-up

| Trigger | Why |
|---|---|
| **The original failure was silent** | wrong numbers, a permission check that failed open, an assumption that quietly broke — these are the ones nobody would have caught without the incident that surfaced them, and the most valuable to record |
| **It was one-way** | the fix involved a data repair, a customer-facing correction, or anything that couldn't be trivially reverted itself |
| **The mental model was secondhand** | DST, unicode, float comparison, collation, concurrency, cache semantics — domains where the *next* person will make the same confidently-wrong assumption unless the ledger says otherwise |
| **The assumption was load-bearing** | other code depended on the wrong belief; the blast radius is why it's worth a permanent record, not just a fix |
| **Blast radius exceeded one person** | shared libraries, public contracts, auth — worth recording even if the fix itself was small |

## Not worth an entry

A typo, a one-line syntax fix, a revert of an experimental branch that was never merged to main,
or anything reverted within minutes with no discovery process behind it — there's no calibration
signal in something that was never actually believed to be correct.

## The question this ledger exists to let someone answer

*"Tell me about a time this codebase was confidently wrong. How did we find out?"*

A useful ledger entry answers this concretely: a specific belief, a specific mechanism of
discovery, and a specific change in what gets checked now. An entry that only says "this was
buggy, now it's fixed" carries none of the signal that makes the ledger worth reading before
touching the area again.
