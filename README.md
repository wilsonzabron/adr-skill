# write-adr

An Agent Skill that writes architecture decision records (ADRs) in a short format based on
[MADR 4.0.0](https://adr.github.io/madr/). Before it writes one, it checks that the decision is worth recording: hard
to reverse, surprising without context, and chosen from real alternatives. If the decision fails a test, it writes no
ADR and says where the reason belongs instead.

It also:

- finds the project's decisions folder (`docs/decisions/`, `docs/adr/`, `doc/adr/` or `docs/architecture/decisions/`)
  and follows the project's own rules where they differ;
- refuses to write a duplicate of an accepted ADR;
- numbers the file, fills the template, and keeps the README index current;
- supersedes an old ADR by changing only its status line;
- runs a bundled checker for file names, numbers, sections, status and index rows.

## Install

Claude Code, as a plugin:

```text
/plugin marketplace add wilsonzabron/adr-skill
/plugin install adr@adr-skill
```

Then ask Claude to record a decision, or run `/adr:write-adr <decision title>`.

Any client that reads Agent Skills, with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add wilsonzabron/adr-skill
```

Or copy `skills/write-adr/` into `.claude/skills/` (one project) or `~/.claude/skills/` (every project).

## What is in it

```text
skills/write-adr/
  SKILL.md                    the steps the agent follows
  assets/adr-template.md      the ADR template
  scripts/check_decisions.py  the checker (Python 3, standard library only)
evals/                        test prompts with the expected behaviour, and a fixture project
```

Run the checker yourself:

```bash
python skills/write-adr/scripts/check_decisions.py docs/decisions
```

It exits with 1 and lists every problem, so it can run in CI.

## The ADR format

Status (with date and deciders), Context, Decision, Consequences and Confirmation, plus Decision drivers, Considered
options and Links when they add something. Confirmation names the test, lint rule or CI check that shows the decision
is followed. A full example is in `evals/fixtures/project/docs/decisions/`.

## Evals

`evals/evals.json` holds four cases: a new ADR, a change that needs none, a supersede, and a duplicate. Run each
prompt in a copy of `evals/fixtures/project/` with the skill installed and compare the result with
`expected_behavior`.

## Licence

MIT. The template is based on MADR (MIT OR CC0-1.0); see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
