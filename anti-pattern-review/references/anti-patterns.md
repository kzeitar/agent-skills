# Anti-Patterns

Habits that look like competence and aren't. Strengths are performable on demand; these *present
as* strengths, which is what makes them durable — many are actively rewarded. Every entry below
names a **Tell** and a **Fix**, tagged by who can act on the fix:

- **individual** — the author can stop doing this directly
- **system** — the environment rewards it; a personal fix alone will fail
- **both** — personal habit with organizational fuel

## Epistemic

**Confident answers to everything** (individual) — never says "I don't know," reads as the
resident expert. Worse than ignorance, because the team stops verifying the claims, and the
wrong ones land downstream unaudited.
*Tell:* no expressed uncertainty, ever, about anything.
*Fix:* use the verified / believed / guessing registers instead of one confident voice.

**Superstitious fixes** (individual) — restart it, add a `sleep`, reorder imports, swallow the
exception. "It works now" is not "it's fixed."
*Tell:* the fix commit message can't explain the mechanism.
*Fix:* never accept a fix you can't explain.

**"It works on my machine" as a conclusion** (individual) — it's a data point (the difference is
environmental, a finite list), not an endpoint.
*Tell:* environment parity is asserted, not checked.
*Fix:* enumerate the actual differences between the two environments instead of stopping at
"works here."

**Always saying "it depends" without landing** (individual) — genuine nuance is one sentence,
followed by a recommendation. Endless hedging is unfalsifiable and therefore safe, and useless to
whoever has to decide today.
*Tell:* the answer never resolves to a recommendation.
*Fix:* "It depends on X. Given that we have X, do Y."

## Craft

**Rewriting instead of understanding** (individual) — "this module is a mess, I'll rewrite it,"
followed by reintroducing bugs the mess was quietly fixing.
*Tell:* the rewrite ships without an audit of what the original code actually handled.
*Fix:* find out why the strange thing is there before removing it.

**Speculative generality** (individual) — a plugin architecture with one plugin, a config system
for a second case that doesn't exist.
*Tell:* any abstraction with exactly one implementation.
*Fix:* the rule of three — build the abstraction on the third real case, not in anticipation of it.

**Test count as a quality proxy** (both) — hundreds of tests that mock every dependency and assert
the mocks were called; green pipeline, zero confidence.
*Tell:* break the implementation on purpose — the suite stays green.
*Fix:* test at the boundary that actually matters, not the dependency graph.

**Documentation as a substitute for simplification** (individual) — a long comment explaining a
function that should have been split up.
*Tell:* the doc is longer than the code.
*Fix:* try to delete the need for the explanation first, then document what remains.

**Cargo-culted practices** (both) — adopting a large company's infrastructure choice without its
constraint. Cousin: perpetual tool churn, a new linter or state library every quarter, each
migration left unfinished.
*Tell:* can't state the constraint that produced the practice being copied.
*Fix:* state the constraint before adopting the practice; if you can't, you don't have the
problem it solves.

## Process and review

**Nitpick reviews** (individual) — fifteen comments on naming and import order, zero on the
missing ownership check. Feels rigorous, costs nothing, reviews the diff and never the design.
*Tell:* every comment is about style; none are about something absent from the design.
*Fix:* use severity labels, and require at least one comment about something missing, not just
something present.

**The oversized solo PR** (both) — thousands of lines nobody can meaningfully review, approved
anyway. The size is itself a measure of how much review was skipped.
*Tell:* the PR took weeks, touches unrelated areas, and no reviewer engaged with more than the
diff summary.
*Fix:* ship increments small enough that one other person can hold the whole thing in their head.

**Self-approval as verification** (individual) — reviewing your own work in the same session that
produced it. Checked against the same model that generated the mistake; the errors are invisible
by construction. This is why this skill refuses to run against its own author's session.
*Tell:* the reviewer and the author are the same context, with no gap in time or perspective.
*Fix:* separate the writer pass and the reviewer pass, in time or in person.

**Perfectionism as procrastination** (individual) — refactoring the build system in week one of a
two-week feature.
*Tell:* the verbal form — "I can't start until requirements are fully specified" — which is
never.
*Fix:* start with the thinnest slice that's specified enough to be wrong about safely.

**Estimation padding instead of communication** (both) — quoting three weeks for a one-week job to
be safe. Destroys the information the estimate was supposed to carry.
*Tell:* delivery consistently and predictably beats the quoted estimate.
*Fix:* give a distribution with named uncertainty instead of a padded single number.

## Operational

**Heroic firefighting** (system) — always the one who fixes the outage, never the one who fixes
the cause.
*Tell:* their perceived value would drop if the system became stable.
*Fix:* reward the absence of incidents, and schedule the cause-fix before the incident closes —
mostly an organizational fix, not a personal-discipline one.

**Alert fatigue, tolerated** (both) — a channel of pages nobody acts on, treated as weather. Every
dismissed benign alert trains the team to ignore the one that matters.
*Tell:* pages get acknowledged and dismissed without anyone asking why they fired.
*Fix:* any alert that fires and needs no action gets fixed or deleted that same week.

**Being the only one who can deploy** (both) — feels like irreplaceability, is a bus factor of
one, and traps the person in the role while everyone else grows.
*Tell:* one name shows up on every deploy, every billing question, every prod-access request.
*Fix:* write the runbook, then have someone else drive it while you watch.

## Interpersonal

**Reflexive contrarianism** (individual) — objecting to every proposal reads as rigor for a while,
then becomes a tax on every discussion.
*Tell:* objects to nearly every proposal, with no more force reserved for the ones that actually
matter.
*Fix:* spend objections selectively, where the cost of being wrong is highest.

**Never pushing back** (both) — pure order-taking looks like professionalism and lets bad specs
ship as bad products.
*Tell:* no design concern ever surfaces before something ships broken.
*Fix:* say the concern once, in writing, even when the final call isn't yours.

**Performative agreement in review** (individual) — "good catch, will fix!" on a suggestion
believed to be wrong. Worse than arguing: either something bad ships, or it doesn't and the
reviewer thinks it did.
*Tell:* the response changes instantly with no evidence of having actually checked the
suggestion.
*Fix:* say what's actually believed, then commit fully once the decision is made either way.

**Meeting avoidance framed as focus** (individual) — sometimes correct; often means decisions get
made without you and you learn about them as constraints later.
*Tell:* decisions arrive already made, as constraints rather than as choices.
*Fix:* show up for the decisions that will constrain the work later; skip the rest freely.

**Cynicism as experience** (individual) — "we tried that in 2019." May be true, but the constraint
may be gone.
*Tell:* "we tried that" ends the conversation instead of naming the constraint.
*Fix:* "we tried that in 2019; it failed because of X; is X still true?"

## Measurement

**Throughput as self-assessment** (both) — lines, PRs merged, tickets closed. Measurable, none of
them the thing.
*Tell:* the person who deleted the most code and fixed the most root causes scores worst on the
dashboard.
*Fix:* measure against the outcome the work was supposed to produce, not the visible unit of
output.

**Volume as productivity, with AI assistance** (both) — a bigger diff can mean proportionally more
review burden and more maintenance surface, not more value delivered.
*Tell:* diff size is treated as evidence of value delivered.
*Fix:* size the diff to the problem, not to what the tool made cheap to produce.

## Using this file

Two ways it goes wrong: as a weapon (every entry describes a behavior, not a person — most people
run two or three of these, and "does this have a second implementation coming?" fixes what "you're
doing speculative generality" only weaponizes), and by ignoring the tags (telling an individual to
stop firefighting in an organization that only rewards firefighting asks them to eat an
organizational cost alone).
