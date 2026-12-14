# Business rules

Status: **revision 4, draft for review.** Covers only the built slice: issuing
a loaner at the school with its device check, and re-checking it. Other
transitions stay in [interaction-states.md](interaction-states.md) and
[customer-workflow.md](customer-workflow.md). Rules restate accepted entries
in [decisions.md](../decisions.md); anything new is marked **Proposed**.

## Scope of this slice

An issue is open and its original device is being repaired. The audiologist
(the owner) takes a loaner from the central office to the school and checks it
there. The prototype records that check at the handoff, in the same step as
issuing the loaner. It does not use "Issued, check pending". That state is
kept for a future feature where staff or the student run the check after the
handoff (see the [brain dump](../scratch/brain-dump.md)).

The prototype acts as the owner. The domain also accepts staff and the student
as the people recording a re-check, for that future feature.

## Rules

| ID | Rule | Source |
|---|---|---|
| LC-R1 | The owner issues a loaner by selecting it and recording the result of its device check in one step. Only the owner issues a loaner. | Decision 2026-12-14 (skip check pending) |
| LC-R2 | The loaner is selected from the loaners at the central office, of the same device type as the issue's device. | Decision 2026-12-14 |
| LC-R3 | A loaner can be issued only on an open issue that has no loaner, or whose loaner has Check failed. Not while the loaner is Confirmed working. | **Proposed** |
| LC-R4 | Passed: the loaner is Confirmed working from the time of the check. | Decision "The receiver checks a device at every handoff" |
| LC-R5 | Failed: the loaner is not Confirmed working. The loaner device starts its own repair cycle under a new issue number, with the central office as its home site. There is no loaner for a loaner. The issue shows Check failed and needs another loaner. | Decision 2026-12-14 |
| LC-R6 | A device check can be recorded again on a loaner that is Confirmed working, by the owner, staff, or the student, and every check is kept. A repeat pass changes nothing else. A repeat fail follows LC-R5. | Decision 2026-12-14 (checks repeat) |
| LC-R7 | Neither issuing a loaner nor a check changes the issue state or the original device. Confirming a loaner never marks the issue Done. | Interaction-states "Rules that must hold" |
| LC-R8 | A loaner is shown as Confirmed working only after a recorded passed check. Green is used only for Confirmed working. | Interaction-states "Rules that must hold" |
| LC-R9 | Time to interim is the time from the issue's first report to the first passed check on any loaner for that issue. It is measured once. A loaner that failed never counts, and a later failure does not undo a measured time. | Decision 2026-12-14 |
| LC-R10 | Until a loaner has passed, the issue shows its age as open, not a time to interim. | VISION "Initial success measures" |
| LC-R11 | The activity lists, in order: loaner issued, check passed or failed (with who recorded it and when). A loaner that fails at the handoff appears as issued and then failed. | Decision 2026-12-14 (activity list). Failed-at-handoff wording: **Proposed** |
| LC-R12 | Durations show whole days and hours, for example "1 day 5 hours" or "1 hour". | Decision 2026-12-14 |

## Assumptions

- **Compatibility is already settled.** Every loaner in the pool is assumed to
  work with the student's own devices, because that work was done before the
  loaner reached the pool. The edge case where a loaner's compatibility is
  unknown is not built. It remains a real edge case to revisit.
- **Waiting for a part is Repairing, in-house repair.** No separate state is
  shown.

## Not built (out of scope for this prototype)

- **"Issued, check pending"** and the dashed pending style in the screens. It
  belongs to the future feature where staff or the student do the check.
- **The failed loaner's repair cycle.** The prototype shows the new issue
  number it gets, and nothing more. That issue is not in the open issues list.
- **A device page** with all information about a device. Device identifiers
  link to a placeholder page.
- **Reporting, repair steps, returning the loaner or the original, and
  closing the issue.** In the audiologist's account the loaner is taken back at
  the visit that returns the repaired device, the next day. That return step
  is not built.

## Open

- **Correcting a mistaken check.** A recorded failure cannot be undone because
  it opens the loaner's repair issue. No correction path is built.
- **Who ran the check.** When the owner records a check, the activity records
  the owner. It does not record which staff member or student was present.
- **A failure after time to interim is measured.** The measured time stands
  (LC-R9), but the student has no hearing access again until a working device
  is confirmed. A measure for that gap is not defined.
- **A loaner that fails at the handoff.** Whether it counts as ever having
  been issued to the student is undecided. LC-R11 records it as issued and
  then failed.
- **Wording.** "Check failed" is provisional in the style guide.
