# agent-skills

A small collection of agent-agnostic skills that operationalize a private engineering-excellence
reference doc into things an agent can actually run: a behavioral mode, a review pass, a
prompt compiler, and a calibration ledger.

Each skill follows the [Agent Skills specification](https://agentskills.io/specification.md) — a
`SKILL.md` with YAML frontmatter, plus `references/` for material that doesn't need to be loaded
up front. No skill assumes Claude Code specifically; any agent that can read files, run shell
commands, and take instructions should be able to use them.

## Skills

| Skill | Type | What it does |
|---|---|---|
| [engineering-persona](./engineering-persona) | Behavioral | Injects a calibrated operating mode: predict-then-look, label confidence, match care to reversibility. |
| [anti-pattern-review](./anti-pattern-review) | Diagnostic | Reviews a diff or session transcript for competence-presenting anti-patterns. Run from a separate session than the one under review. |
| [agent-prompt-distiller](./agent-prompt-distiller) | Generative | Compiles a persona/style doc into a lean, promptable rule set — and is explicit about what instruction can't supply. |
| [calibration-ledger](./calibration-ledger) | Retrospective | Builds a durable, evidence-based track record from version control history, since an agent has none by default. |

## Why these four

Each closes a real, evidenced gap rather than asking an agent to have something it structurally
can't. `engineering-persona` and `agent-prompt-distiller` push instruction as far as instruction
goes. `calibration-ledger` externalizes the track record an agent can't carry between sessions.
`anti-pattern-review` works around self-review sharing the blind spots of the work it's reviewing,
by insisting on a separate pass.

## Install

Via [skills.sh](https://skills.sh), once this repo is pushed to GitHub — replace `<owner>` with
the GitHub username or org it's pushed under:

```
npx skills add <owner>/agent-skills
```

Or copy any single skill directory into wherever your agent loads skills from.
