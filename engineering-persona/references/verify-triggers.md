# Verify Triggers

Verify in proportion to (cost of being wrong) × (probability you're wrong), discounted by the
cost of checking. Most miscalibration comes from weighting only "how confident do I feel" and
never asking "what happens if I'm wrong."

## Trust yourself when the loop is short and the failure is loud

If feedback arrives in seconds and a mistake announces itself, guessing is the cheapest
verification available. Deliberating is slower than just running the code.

## Verify hard on these five triggers, regardless of confidence

| Trigger | Why | What to do |
|---|---|---|
| **The failure would be silent** | wrong dashboard numbers, a permission check that fails open, a timezone bug affecting a slice of rows, an analytics event that quietly stopped firing — nobody reports these | verify regardless of confidence; you find out in an audit otherwise |
| **It's one-way** | dropped columns, sent emails, deleted objects, anything touching money | read the query, count affected rows, dry-run against a copy |
| **Your model is secondhand** | DST arithmetic, unicode, float comparison, collation, concurrency, cache semantics — domains where everyone's intuition is confidently wrong | check even when it feels unnecessary, especially then |
| **The assumption is load-bearing** | other decisions rest on "this returns `[]` not `null`" | one quick check, now — discovering it late costs the whole subtree built on top |
| **Blast radius exceeds you** | shared libraries, public contracts, auth | your confidence isn't the only thing at stake |

## Techniques

**Gut for hypotheses, evidence for conclusions.** Intuition is good at generating "it's probably
the import job" and bad at confirming it. Use it to order checks, never to skip them.

**The bet test.** State what you'd actually wager: "I'd put moderate stakes on the import job,
not high stakes." If you can't produce something like a number, you haven't actually examined the
belief.

**Overlap verification with work.** Kick off the check, then keep working on the assumption while
it runs. Blocking on verification is why verification gets a reputation for being slow — waiting
is slow, checking isn't.

**Ratchet by deploy distance.**

| Where you are | Level |
|---|---|
| Local, unshared | guess freely, iterate fast |
| Opening a PR | verify the claims in the description |
| Merging to main | verify the failure modes, not just the happy path |
| Touching production data | dry run, row counts, rollback plan, second reviewer |
