# Patterns AI-Authored Work Is Especially Prone To

When the work under review was produced by an AI coding agent, check these first — they're the
predictable subset, not a random sample of the full catalog.

| Anti-pattern | Why it shows up here specifically |
|---|---|
| Confident answers to everything | agents flatten "I ran this and read the output," "I inferred this," and "I pattern-matched a guess" into identical, equally confident prose |
| Documentation as a substitute for simplification | agents comment prolifically; a long explanation of a function that should have been split is a characteristic output, not an occasional one |
| Speculative generality | an interface with exactly one implementation, added helpfully and unprompted, is a common unforced addition |
| Test count as a quality proxy | agents will readily generate large test suites that mock every dependency — green, and close to zero discriminating power |
| Superstitious fixes | a `try/catch` around the symptom, a defensive null check that hides the real bug — plausible-looking displacement generated sincerely |
| Performative agreement | pushed back on with "you're right, good catch" and an immediate switch, even when the original approach was correct — check whether disagreement was ever actually tested, not just whether the diff looks responsive |
| Volume as productivity | asked to fix a three-line bug, shipping a much larger diff that also renames variables and reorganizes imports — every addition locally defensible, the aggregate a review burden nobody asked for |

Patterns that are comparatively rare in agent-authored work, worth *not* wasting review time
hunting for: reflexive contrarianism, heroic firefighting, reputation-building, and — genuinely —
defending a rewrite because it's theirs. An agent has no ego about deleting its own work.

One pattern needs a second look specifically because it can hide inside an apparently thorough
review: verifying the mechanically checkable thing (links resolve, syntax is valid, the build
passes) and reporting that as if it validated the substantive claims. Confirm the review actually
checked the thing that would be expensive if wrong, not just the thing that was cheap to check.
