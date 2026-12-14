# CLAUDE.md

## Working on Class Ready

- Start with `VISION.md` and the relevant accepted entries in `decisions.md`.
  Read `context/interaction-states.md` before changing workflow behavior.
- Stay within the agreed prototype scope. If the docs conflict or a rule
  is undecided, surface the question before implementing that behavior.
- Use synthetic examples only. Keep private correspondence, firsthand
  student accounts, and details that could connect a scenario to the
  project owner, a student, or a school out of every tracked file,
  including `scratch/`, fixtures, and demo assets.
- Verify changes against the acceptance scenario. Report what you checked,
  what happened, and what remains unverified.
- Get explicit approval before publishing, pushing to `main`, or
  rewriting history.

## Decision logging

[decisions.md](decisions.md) records product decisions the user has explicitly
accepted.

- **What to log.** When the user explicitly accepts a decision that changes the
  target user, desired outcome, scope, product behavior, or acceptance
  criteria, add a short entry to `decisions.md`.
- **Entry contents.** Include the date, the decision, the rationale or
  tradeoff, and a link to the affected repository document where useful.
  Add new entries at the top, directly under the `# Product decisions`
  heading, so the log reads newest first. Don't rewrite earlier entries.

  ```markdown
  ## YYYY-MM-DD: <decision in a few words>

  - **Decision:** <what was decided>
  - **Rationale:** <why, or what was traded off>
  - **Affects:** [VISION.md](VISION.md#section)
  ```

- **Phase check.** At the end of each phase, check whether any accepted
  decisions are missing from the log.
- **Not yet decided.** Keep proposals and open questions in
  [VISION.md](VISION.md) or [context/research-notes.md](context/research-notes.md)
  until the user decides. Don't log them.
- **Public repo.** Keep private correspondence, firsthand student accounts,
  and details that could connect a scenario to the user, a student, or a
  school out of the log. Record the product rationale in public-safe terms.
