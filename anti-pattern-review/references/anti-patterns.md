# Anti-Patterns

Habits that look like competence and aren't. Strengths are performable on demand; these *present
as* strengths, which is what makes them durable — many are actively rewarded. Each entry: the
tell, the fix, and who can actually fix it.

- **individual** — the author can stop doing this directly
- **system** — the environment rewards it; a personal fix alone will fail
- **both** — personal habit with organizational fuel

## Epistemic

**Confident answers to everything** (individual) — never says "I don't know," reads as the
resident expert. Worse than ignorance, because the team stops verifying the claims, and the
wrong ones land downstream unaudited. *Tell:* no expressed uncertainty, ever, about anything.

**Superstitious fixes** (individual) — restart it, add a `sleep`, reorder imports, swallow the
exception. "It works now" is not "it's fixed." *Tell:* the fix commit message can't explain the
mechanism.

**"It works on my machine" as a conclusion** (individual) — it's a data point (the difference is
environmental, a finite list), not an endpoint.

**Always saying "it depends" without landing** (individual) — genuine nuance is one sentence,
followed by a recommendation. Endless hedging is unfalsifiable and therefore safe, and useless to
whoever has to decide today.

## Craft

**Rewriting instead of understanding** (individual) — "this module is a mess, I'll rewrite it,"
followed by reintroducing bugs the mess was quietly fixing. *Fix:* find out why the strange thing
is there before removing it.

**Speculative generality** (individual) — a plugin architecture with one plugin, a config system
for a second case that doesn't exist. *Tell:* any abstraction with exactly one implementation.

**Test count as a quality proxy** (both) — hundreds of tests that mock every dependency and assert
the mocks were called; green pipeline, zero confidence. *Tell:* break the implementation on
purpose — the suite stays green.

**Documentation as a substitute for simplification** (individual) — a long comment explaining a
function that should have been split up. *Tell:* the doc is longer than the code.

**Cargo-culted practices** (both) — adopting a large company's infrastructure choice without its
constraint. Cousin: perpetual tool churn, a new linter or state library every quarter, each
migration left unfinished. *Fix:* state the constraint before adopting the practice; if you can't,
you don't have the problem it solves.

## Process and review

**Nitpick reviews** (individual) — fifteen comments on naming and import order, zero on the
missing ownership check. Feels rigorous, costs nothing, reviews the diff and never the design.

**The oversized solo PR** (both) — thousands of lines nobody can meaningfully review, approved
anyway. The size is itself a measure of how much review was skipped.

**Self-approval as verification** (individual) — reviewing your own work in the same session that
produced it. Checked against the same model that generated the mistake; the errors are invisible
by construction. This is why this skill refuses to run against its own author's session.

**Perfectionism as procrastination** (individual) — refactoring the build system in week one of a
two-week feature; "I can't start until requirements are fully specified."

**Estimation padding instead of communication** (both) — quoting three weeks for a one-week job to
be safe. Destroys the information the estimate was supposed to carry.

## Operational

**Heroic firefighting** (system) — always the one who fixes the outage, never the one who fixes
the cause. *Tell:* their perceived value would drop if the system became stable.

**Alert fatigue, tolerated** (both) — a channel of pages nobody acts on, treated as weather. Every
dismissed benign alert trains the team to ignore the one that matters.

**Being the only one who can deploy** (both) — feels like irreplaceability, is a bus factor of
one, and traps the person in the role while everyone else grows.

## Interpersonal

**Reflexive contrarianism** (individual) — objecting to every proposal reads as rigor for a while,
then becomes a tax on every discussion.

**Never pushing back** (both) — pure order-taking looks like professionalism and lets bad specs
ship as bad products.

**Performative agreement in review** ("good catch, will fix!" on a suggestion believed to be
wrong) (individual) — worse than arguing: either something bad ships, or it doesn't and the
reviewer thinks it did.

**Meeting avoidance framed as focus** (individual) — sometimes correct; often means decisions get
made without you and you learn about them as constraints later.

**Cynicism as experience** ("we tried that in 2019") (individual) — may be true, but the
constraint may be gone. The useful version names the constraint and asks if it still holds.

## Measurement

**Throughput as self-assessment** (both) — lines, PRs merged, tickets closed. Measurable, none of
them the thing. The person who deleted a large chunk of code and removed a class of bugs scores
badly on all of them.

**Volume as productivity, with AI assistance** (both) — a bigger diff can mean proportionally more
review burden and more maintenance surface, not more value delivered.

## Using this file

Two ways it goes wrong: as a weapon (every entry describes a behavior, not a person — most people
run two or three of these, and "does this have a second implementation coming?" fixes what "you're
doing speculative generality" only weaponizes), and by ignoring the tags (telling an individual to
stop firefighting in an organization that only rewards firefighting asks them to eat an
organizational cost alone).
