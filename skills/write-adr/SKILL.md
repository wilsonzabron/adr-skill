---
name: write-adr
description: Writes or supersedes an architecture decision record (ADR) in a short MADR-based format, after checking that the decision deserves one. Use when a change affects the data model, security, a public API or event contract, service boundaries, the build or deploy layout, or adds a dependency that is hard to remove, or when the user asks to record, write or supersede an ADR.
license: MIT
argument-hint: "<short decision title> [supersedes NNNN]"
---

# Write an ADR

An ADR records one decision that a later reader would otherwise question. Keep each one short, keep the index current,
and never edit an accepted ADR's body: a changed decision gets a new ADR that supersedes the old one.

## 1. Find the decisions folder

Use the first folder that exists: `docs/decisions/`, `docs/adr/`, `doc/adr/`, `docs/architecture/decisions/`. If none
exists, ask the user before creating `docs/decisions/` with a `README.md` index (copy the index table below) and the
template from [assets/adr-template.md](assets/adr-template.md) saved as `adr-template.md`.

Read the folder's `README.md` or index and the project's own rules first (for example `CLAUDE.md` or
`CONTRIBUTING.md`). Where they differ from this skill, the project wins.

## 2. Check the decision needs an ADR

Look for one when a change affects the data model, security, a public API or event contract, service boundaries, the
build or deploy layout, or adds a dependency that will be hard to remove. Write it only if all three tests pass:

- **Hard to reverse:** changing your mind later costs real work or breaks a user.
- **Surprising without context:** a later reader would ask why it was done this way.
- **A real trade-off:** there were other options and one was picked for stated reasons.

If one test fails, write no ADR. Tell the user, and put the reason in the ticket or the commit message instead. Local
refactors never get one. One decision per ADR.

## 3. Check it is not already decided

Search the index and the ADR titles for the topic. If an accepted ADR already covers it, do not write a duplicate: say
so and follow it. If the new decision changes an accepted one, the new ADR supersedes it (step 6).

## 4. Number and name it

Take the highest four-digit number in the folder plus one (`0001` in an empty folder). Never reuse or renumber. Name the
file `NNNN-the-decision-in-lowercase-kebab-case.md`, with a title that states the decision ("Use PostgreSQL for
billing", not "Database choice").

## 5. Write it from the template

Copy [assets/adr-template.md](assets/adr-template.md). Aim for under 40 lines.

- **Status:** `proposed` until the user accepts it. Write `accepted` only when the user has decided. Add the date and
  who decided.
- **Context:** two or three sentences: the problem, the evidence (code, measurements, credible sources), why now.
- **Decision:** the chosen option, why it wins, and the concrete rules that follow from it.
- **Consequences:** the good and the bad, only the ones a reader would not guess.
- **Confirmation:** the test, lint rule, CI check or review step that proves the decision is followed. If none exists
  yet, name the one that must be added.
- **Decision drivers, Considered options, Links:** only when they add something. Keep each rejected option that a
  later reader would otherwise propose again, with the reason it lost.

Write plainly: facts and sources, no sales words, no hedging.

## 6. Supersede, if it replaces an ADR

Add `Supersedes NNNN` to the new ADR's Links. In the old ADR change only the status line, to `superseded by NNNN`;
leave its body as it is. If the new ADR replaces only part of the old one, say which part on the old status line
(`accepted; the retry rule superseded by NNNN`).

## 7. Update the index

Add a row to the folder's `README.md` table, and update the old row when you superseded one:

```markdown
| ADR | Decision | Status |
|---|---|---|
| [0001](0001-use-postgresql-for-billing.md) | Use PostgreSQL for billing | accepted |
```

## 8. Check it

Run the bundled checker (its path is relative to this skill's folder) on the decisions folder and fix every problem it
prints:

```bash
python scripts/check_decisions.py docs/decisions
```

It checks file names, unique numbers, the required sections, a valid status and an index row for every ADR. Then tell
the user which ADR you wrote and which checks its Confirmation section requires. Do not commit unless the user asks.
