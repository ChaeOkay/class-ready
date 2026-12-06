# Product decisions

## 2026-12-06: Desired outcome is owner-side tracking to confirmed working

- **Decision:** The desired outcome is that the person who owns and
  manages assistive devices, such as a district specialist, can track an
  issue from its first report until the device is confirmed working. The
  owner can also see whether a loaner is in use and whether it has been
  confirmed working, and how long each issue took from first report to
  confirmed working.
  Staff and the student report issues and confirm the device is working.
  The owner is the primary user.
- **Rationale:** The owner is the only role that sees the whole path from
  failure to repair to return. Trade-off: the evidence comes from the
  school side, so the owner's current tracking practice is unverified.
  Time lost to learning is not a measure, because it is outside the
  owner's control.
- **Affects:** [VISION.md](VISION.md#desired-outcome)

## 2026-12-06: Not trying to improve learning

- **Decision:** The product aims at a tracked path from issue to
  confirmed working. Improving or measuring learning outcomes is a
  non-goal.
- **Rationale:** Restored device function does not show improved
  learning, and a synthetic prototype cannot test it. Trade-off: success
  measures must rest on the tracked path, not on student results.
- **Affects:** [VISION.md](VISION.md#scope-and-non-goals)

## 2026-12-06: Narrow to district-owned special education devices

- **Decision:** The problem is narrowed to assistive devices that the
  district owns and a specialist manages for students in special
  education, with assistive listening devices as the anchor case. The
  school-managed laptop loaner workflow is out of scope.
- **Rationale:** Loaner swaps for school-owned laptops resolved quickly
  and showed no failure in the one account available. Trade-off: the
  narrower scope follows the better-evidenced case but excludes the
  general-education workflow and shrinks the story.
- **Affects:** [VISION.md](VISION.md#customer-context)
