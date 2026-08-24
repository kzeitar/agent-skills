# The Promptable / Harness / Structural Taxonomy

A method for classifying any rule extracted from a persona or best-practices document, with
worked examples.

## Promptable

Closeable by instruction alone — a system prompt or a direct ask, honored in the current session.

*Examples:* "state your prediction before running a command," "label a claim as verified, believed,
or guessing," "state the diff budget before starting, and don't exceed it," "include the error
path and the empty state, not just the happy path."

*How to recognize it:* the rule describes a specific, checkable behavior within a single session,
not something that depends on history or felt experience. If you can imagine an agent doing it
correctly the very first time it's asked, it's promptable.

## Harness

Instruction alone doesn't produce this reliably; it needs something external — a memory file, a
CI check, a required review step, a linter rule — and once that infrastructure exists, the rule
becomes enforceable rather than aspirational.

*Examples:* "don't repeat a mistake this codebase has made before" needs a notes file that
survives between sessions to check against. "Never merge without a second reviewer on production
data changes" needs an actual review gate, not just a request. "Track your own calibration over
time" needs a ledger that accumulates entries across sessions.

*How to recognize it:* the rule implicitly assumes information or enforcement that doesn't exist
inside a single conversation. The fix is not to drop the rule but to name the piece of
infrastructure it depends on and instruct the agent to use or build it.

## Structural

Not closeable by instruction or by better tooling at the current level — it depends on something
accumulated over real time, or a felt consequence, that a single session or even a well-designed
harness can't substitute for.

*Examples:* "the discomfort of being paged at 3am for your own mistake" — there is no prompt that
produces the felt weight of on-call consequence. "Taste, as delayed feedback from watching your
own decisions age over years" — no single session has that history. "Organizational politics, who
actually decides" — not observable from the text of the request.

*How to recognize it:* the rule is really describing an experience or an accumulated record, not
a checkable action. If the honest answer to "could a well-designed harness fix this?" is no, it's
structural, not harness.

## The tell that you've misclassified something

If a "promptable" rule keeps failing to hold even after being stated clearly and directly, it's
probably actually a harness rule in disguise — the missing piece is usually a persistent record
of "we've been burned by this before," not a clearer sentence.

If a "harness" rule still doesn't hold even with the infrastructure in place, check whether it's
actually structural — infrastructure can supply information, but it can't supply the judgment
required to act on it correctly every time.
