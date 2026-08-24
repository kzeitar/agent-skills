---
name: agent-prompt-distiller
description: Compile a narrative persona, style guide, or best-practices document into a compact, imperative rule set suitable for an agent's system prompt or project instructions. Separates rules an agent can follow from instruction alone (promptable) from ones that need tooling or memory (harness) and ones no instruction can supply (structural) — and is explicit about the last category instead of shipping a checklist the agent will only pretend to follow. Use whenever turning a philosophy doc, team norms doc, style guide, onboarding doc, or engineering handbook into an agent prompt or a file like CLAUDE.md or AGENTS.md — including requests like "turn our eng principles into a system prompt" or "what should go in our agent instructions file," even if the user doesn't use the word "distill."
metadata:
  category: generative
---

# Agent Prompt Distiller

## The problem this avoids

Handing a full narrative document to an agent as "read this and follow it" produces the exact
failure it's trying to prevent: the agent acquires the rules as text with no experience of the
situations that produced them, which is the definition of cargo-culting. A good distillation
doesn't just compress — it separates what instruction can actually do from what it can't, and is
honest about the difference in the output itself.

## Process

1. **Read the full source document(s).** Don't distill from a summary of a summary.

2. **Extract every imperative or rule-shaped statement** — anything phrased as "do X," "never Y,"
   or an explicit checklist item. Narrative justification and stories stay behind; only pull the
   rule itself, plus enough context to know when it applies.

3. **Classify each extracted rule** using the taxonomy in `references/taxonomy.md`:
   - **Promptable** — an agent can follow this directly from being told, in the current session.
     Most concrete behavioral rules ("state your prediction before running the command") fall here.
   - **Harness** — instruction alone doesn't produce this; it needs external tooling, memory, or
     process (a notes file, a CI gate, a review requirement) to actually hold.
   - **Structural** — not closeable by instruction or by better tooling at all; it depends on
     something accumulated over time (a track record, felt consequences) that a single session
     can't have.

   A single source rule is often two rules wearing one sentence — an actionable core plus a felt
   or accumulated reason for it (e.g. "you own it in production" is partly promptable — say what
   you did, don't hide the failure — and partly structural — the actual weight of being paged for
   your own mistake). Split these rather than filing the whole sentence under whichever category
   its most memorable clause suggests. Losing the promptable residue to an honest structural
   caveat is still a loss.

4. **Handle each category differently in the output:**
   - Promptable rules: keep, as a numbered imperative list, one sentence each.
   - Harness rules: don't drop them — reframe as a concrete instruction to *use or create* the
     missing piece of infrastructure (e.g., "before touching area X, check the project's notes
     file for prior mistakes there; add an entry if you find a new one").
   - Structural rules: state plainly, in the output itself, that instruction can't produce this,
     rather than including it as if a system prompt could summon it. A dropped rule with no
     explanation looks like an oversight; a named limitation is useful information for whoever
     reads the prompt later.

5. **Flag rules with known exceptions.** If the source material names conditions under which a
   rule doesn't apply, carry the condition forward, not just the rule. A rule stripped of its
   constraint is the guideline without the reason it exists — the raw material of cargo-culting.

6. **Include a stopping-rule reminder in the output**, even if the source document doesn't have
   one explicitly: a stated diff/scope budget and an explicit finish line. This is consistently
   the cheapest gap to close by instruction alone, and skipping it is a common failure mode of
   agent-authored prompts distilled from human-authored source material.

## Output format

```
## Operating rules
1. <imperative sentence>
2. <imperative sentence>
...

## Requires infrastructure, not just instruction
- <rule>: <what to set up — a file, a gate, a habit — and where>
...

## Cannot be supplied by this prompt
- <what the source material asks for>: <why instruction can't produce it, one sentence>
...
```

Keep the final rule list short enough to actually be read each session — a hundred-line prompt
gets skimmed once and ignored. If the source material produces more than roughly twenty
promptable rules, that's a signal to group and re-derive rather than list all of them.
