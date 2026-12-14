# Product decisions

## 2026-12-14: Durations show days and hours

- **Decision:** Durations in the prototype show whole days and hours, for
  example "1 day 5 hours" or "1 hour", and "Under 1 hour" below that.
- **Rationale:** The audiologist's account runs in hours, such as 1 hour to a
  working loaner and 29 hours to a confirmed original. Showing days only
  would read 29 hours as "1 day". Trade-off: two units are a little longer
  to read than one.
- **Affects:** [business-rules.md](context/business-rules.md)

## 2026-12-14: The prototype skips "Issued, check pending"; the loaner is checked at the handoff

- **Decision:** In the prototype the audiologist checks the loaner at the
  school and records the result in the same step as issuing it, so the
  loaner is Confirmed working or Check failed and never Issued, check
  pending. "Issued, check pending" is kept for a future feature where staff
  or the student run the check after the handoff. This changes the first
  stage change in the 2026-12-14 entry on the first prototype stage change:
  that entry stays as written.
- **Rationale:** In the audiologist's account the check happens on the spot,
  so the pending state would last minutes. Trade-off: the prototype no longer
  demonstrates that a pending device never looks working. That principle is
  still in the design system and returns with the future feature.
- **Affects:** [business-rules.md](context/business-rules.md),
  [acceptance-criteria.md](context/acceptance-criteria.md),
  [interaction-states.md](context/interaction-states.md)

## 2026-12-14: Waiting for a part counts as in-house repair

- **Decision:** When the audiologist is waiting for a part to be mailed in
  after consulting manufacturer support, the original device stays in
  Repairing, in-house repair. No new sub-state is added. This keeps the three
  sub-states in "Repairing has three sub-states" as they are.
- **Rationale:** The device is with the owner and the owner is doing the
  repair, so the existing sub-state fits and the vocabulary stays small.
  Trade-off: time spent waiting for a part is not shown apart from repair
  time, which the "make waiting visible" experience principle asks for.
- **Affects:** [customer-workflow.md](context/customer-workflow.md),
  [VISION.md](VISION.md#experience-principles)

## 2026-12-14: Loaner compatibility is assumed settled for the prototype

- **Decision:** The prototype assumes every loaner works with the student's
  own devices, because that compatibility work is done before a loaner
  reaches the pool. The case where compatibility is unknown is an edge case
  to mention, not to build.
- **Rationale:** Keeps the slice small and the replacement picker simple.
  Trade-off: the picker cannot warn about a loaner that will not pair, and
  the "Compatibility unknown" state in the style guide goes unused here.
- **Affects:** [business-rules.md](context/business-rules.md#assumptions),
  [interaction-states.md](context/interaction-states.md#open)

## 2026-12-14: Time to interim counts the first passed check on any loaner

- **Decision:** Time to interim is the time from an issue's first report to
  the first passed check on any loaner for that issue. A loaner that failed
  its check never counts, and a later failure does not undo a measured time.
  Replacement loaners come from the central office, of the same device type
  as the issue's device. This answers the open question about how a failed
  loaner counts, and refines the 2026-12-06 time-measures entry, which stays
  as written.
- **Rationale:** Ties the measure to the school's confirmation, as before.
  Trade-off: after a later failure the student has no hearing access again,
  and no measure covers that gap yet.
- **Affects:** [VISION.md](VISION.md#initial-success-measures),
  [business-rules.md](context/business-rules.md)

## 2026-12-14: A failed loaner gets its own repair issue; the issue gets a replacement

- **Decision:** A loaner that fails a device check is a device in need of
  repair, so it starts its own repair cycle under a new issue number. Its
  home site is the audiologist's home site, assumed to be a central office.
  There is no loaner for a loaner. The current issue shows the loaner as
  Check failed and needs a new loaner, which the owner selects. For the
  prototype, the failed loaner's repair cycle and a device "show page" are
  out of scope: the prototype shows the failure, the new issue number, and a
  replacement loaner that follows the happy path on synthetic data. Device
  identifiers link to a placeholder. This refines the two earlier entries on
  a device that fails its check, which stay as written.
- **Rationale:** Keeps one issue about one student's access and moves the
  broken loaner into the repair flow that already exists for devices.
  Trade-off: the prototype shows an issue number that leads nowhere, and how
  a failed loaner counts toward time to interim is only proposed (first
  passed check on any loaner for the issue), not confirmed.
- **Affects:** [business-rules.md](context/business-rules.md),
  [interaction-states.md](context/interaction-states.md)

## 2026-12-14: Device checks can repeat, and the owner can record them

- **Decision:** A device check can be recorded more than once on a loaner,
  and each one is kept in an activity list. The owner can record a check
  as well as staff or the student. Moving checks from the owner to staff is
  a possible later feature ([brain dump](scratch/brain-dump.md)). This
  changes the Confirmed working setter in the "Who sets each state" entry,
  which stays as written.
- **Rationale:** Routine checks recur, and the owner is the primary user, so
  the prototype can demonstrate the check without a second role. Trade-off:
  the activity cannot say which staff member or student ran the physical
  check when the owner records it, and the school's confirmation is no longer
  separate from the owner's own record.
- **Affects:** [business-rules.md](context/business-rules.md),
  [interaction-states.md](context/interaction-states.md)

## 2026-12-14: First prototype stage change is the school's device check on an issued loaner

- **Decision:** The React and TypeScript prototype, with a mock API and
  acceptance tests, builds one stage change first: staff or the student
  record the device check on a loaner that is Issued, check pending.
  Passed makes it Confirmed working; failed sends it back to Reported.
  Reporting, repair, return, and closing an issue are not built yet.
- **Rationale:** This is the moment where a loaner being assigned must not
  read as access restored, and it ends the clock for time to interim.
  Trade-off: the prototype starts mid-story with seeded issues, and the
  failed branch touches the open question of how a failed loaner counts
  toward time to interim, which stays open.
- **Affects:** [VISION.md](VISION.md#business-rules),
  [business-rules.md](context/business-rules.md),
  [acceptance-criteria.md](context/acceptance-criteria.md)

## 2026-12-14: Defer automated design-consistency checks

- **Decision:** Hold off on automated checks that keep styling consistent
  (token sync, contrast, style lint, accessibility scan, and AI-assisted
  review rules) until implementation begins.
- **Rationale:** There is no application code to check yet, and the design
  system is still changing. Trade-off: the three design-system files
  (`style-guide.html`, `tokens.css`, `design-tokens.json`) are kept in
  sync by hand until then, so they can drift.
- **Affects:** [design-system/](design-system/)

## 2026-12-14: Prototype device types limited to a neck-worn microphone and its two boots

- **Decision:** The prototype covers three device types: the neck-worn
  microphone, the cochlear implant boot, and the hearing aid boot.
  Batteries and chargers are out of scope for now.
- **Rationale:** A narrower set keeps one complete workflow demonstrable
  within the time budget. Trade-off: the demo does not show how
  accessories that may be replaced rather than repaired fit the issue,
  device, and loaner tracks. How a boot's fit with the microphone is
  shown is still open.
- **Affects:** [VISION.md](VISION.md#scope-and-non-goals),
  [design-system/](design-system/)

## 2026-12-06: Time measures run from the original's first report to the school

- **Decision:** Time to interim is the time from the first report of the
  original device to the loaner confirmed working at the school. Time to
  resolution is the time from the first report of the original device to
  the original device returned and confirmed working at the school.
- **Rationale:** Both measures end where staff or the student confirm the
  device check passed, which keeps them tied to the school's
  confirmation. Trade-off: "returned" does not fit an issue fixed
  remotely, where the original never leaves the school, so the measure
  needs a rule for early exits. How a loaner that fails its check counts
  toward time to interim is still open.
- **Affects:** [VISION.md](VISION.md#initial-success-measures),
  [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: Who sets each state

- **Decision:** For the original device, staff or the student set
  Reported, the educational audiologist sets Repairing and Returned
  (check pending), and staff or the student set Confirmed working by
  confirming that the device check passed. For the loaner, the
  educational audiologist sets Issued (check pending) and Returned
  (check pending), and staff or the student set Confirmed working after
  issue. The issue reaches Done while the loaner is still Returned
  (check pending). A returned loaner that fails the owner's check goes to
  Reported.
- **Rationale:** Each state has one role that sets it, which the
  interface and the measures can rely on. Trade-off: the audiologist
  sets the original's Returned (check pending) even though the school
  has received it, so the status does not record who received the
  device. The issue can close before the loaner is confirmed working
  again.
- **Affects:** [customer-workflow.md](context/customer-workflow.md),
  [interaction-states.md](context/interaction-states.md),
  [VISION.md](VISION.md#business-rules)

## 2026-12-06: Where a failed check sends a device depends on its history

- **Decision:** A device that was confirmed working and then fails a
  check, such as a loaner failing its Issued check, starts the same
  cycle as the original device, beginning with Reported. A device that
  was never confirmed working, such as the original failing its return
  check, goes back to Repairing. This refines the previous entry, which
  stays as written.
- **Rationale:** Reported marks a new failure in a device that had
  worked, and Repairing continues work that never finished. Trade-off:
  the rule needs each device to keep a history of whether it was ever
  confirmed working, and the earlier entry's "beginning with Reported"
  no longer holds for every device.
- **Affects:** [customer-workflow.md](context/customer-workflow.md),
  [interaction-states.md](context/interaction-states.md),
  [VISION.md](VISION.md#business-rules)

## 2026-12-06: A device that fails its check starts the same cycle

- **Decision:** If a loaner fails its Issued check, it starts the same
  cycle as the original device, beginning with Reported. This answers
  the sketch's question about a loaner that does not pass its check.
- **Rationale:** Any device, loaner or original, goes through the same
  states, so a failed loaner needs no special path. Trade-off: one issue
  can then involve several devices in separate cycles, and the time
  measures must say how they count. Time to interim is not yet defined
  for that case.
- **Affects:** [customer-workflow.md](context/customer-workflow.md),
  [interaction-states.md](context/interaction-states.md),
  [VISION.md](VISION.md#business-rules)

## 2026-12-06: Repairing has three sub-states

- **Decision:** While the original device is Repairing, it is in one of
  three sub-states: Triage, In-house repair, or Off-site repair. This
  defines the sub-states left open in the previous entry. What ends
  Repairing and what moves a device between sub-states remain open for
  Phase 4.
- **Rationale:** The sub-states keep Repairing a single status while
  showing what kind of work is under way. Trade-off: Off-site repair
  overlaps with the "At repair facility" location, so status and
  location must stay separate fields even when they usually agree.
- **Affects:** [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: The original device has four statuses

- **Decision:** The original device's statuses are Reported, Repairing,
  Returned (shown as "Returned, check pending"), and Confirmed working.
  "Repaired" and "Ready for pickup" are dropped, and the location shows
  the trip back to the school. This supersedes the Repaired and Ready for
  pickup terms in the status vocabulary entry, which stays as written.
- **Rationale:** The original goes through the same states as a loaner,
  and the location already says where it is. Trade-off: with Repaired
  gone, nothing marks the moment the owner considers the device fixed,
  so that moment must come from Repairing's sub-states or checklist,
  which Phase 4 defines.
- **Affects:** [customer-workflow.md](context/customer-workflow.md),
  [VISION.md](VISION.md#business-rules)

## 2026-12-06: Repairing is one status, with sub-states or a checklist

- **Decision:** The original device has a single "Repairing" status that
  covers triage through off-site work, and the device's location shows
  where the work happens. Steps within Repairing are sub-states or a
  checklist, to be defined in Phase 4. This supersedes the "Off-site
  repairing" status in the previous rename entry.
- **Rationale:** Keeps status and location separate, as the experience
  principles require. Trade-off: the status alone no longer says whether
  the work is on site or at a repair facility, and the sub-states or
  checklist are undefined until Phase 4.
- **Affects:** [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: Triaging becomes Repairing; Repairing becomes Off-site repairing

- **Decision:** For the original device, the status "Triaging" is renamed
  "Repairing", and the status "Repairing" is renamed "Off-site
  repairing". The sketch uses the new names throughout, including the
  early exits and the Phase 4 open question.
- **Rationale:** Triage and on-site repair are both work toward a fix, so
  one status, Repairing, covers them, and Off-site repairing says that
  the work has moved to a repair facility. Trade-off: "Off-site" puts a
  location into a status, which overlaps with the "At repair facility"
  location and weakens the rule that location and status stay separate.
- **Affects:** [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: Issued is a handoff out, Returned is a handoff back

- **Decision:** A device handed out to the school is "Issued, check
  pending" until the receiver's check passes. A device handed back is
  "Returned, check pending". The original returning to the school after
  repair uses "Returned, check pending", and so does a loaner returning
  to the owner. This supersedes the earlier entry's use of "Issued,
  check pending" for the original.
- **Rationale:** Any device, loaner or original, goes through the same
  states, and the receiver checks it at every handoff. Issued and
  Returned name the direction of the handoff. Trade-off: the issue can be
  Done while the loaner's return check is still pending.
- **Affects:** [customer-workflow.md](context/customer-workflow.md),
  [VISION.md](VISION.md#business-rules)

## 2026-12-06: Issued, check pending marks a device awaiting its check

- **Decision:** When the receiver has a device and has not yet run the
  device check, its status is "Issued, check pending". This applies to
  the original device and to a loaner. For the original, it follows
  Ready for pickup and replaces the sketch's earlier "Received, device
  check pending".
- **Rationale:** Any device, whether a loaner or the original, should go
  through the same set of states, so one term serves both and the status
  vocabulary stays small. It also matches the handoff rule. Trade-off:
  "Issued" fits a loaner more naturally than a repaired device the
  school already owns, so the term may need revisiting.
- **Affects:** [customer-workflow.md](context/customer-workflow.md),
  [VISION.md](VISION.md#business-rules)

## 2026-12-06: The receiver checks a device at every handoff

- **Decision:** Whenever a device changes hands, the receiver runs the
  device check. A loaner is checked when the owner receives it, so it
  starts as Confirmed working, and checked again when the school receives
  it, so it shows "check pending" until that check passes. Confirmed
  working therefore means the receiver's check passed. For a device that
  reaches the school, the receiver is staff or the student. This
  broadens the Confirmed working definition in the status vocabulary
  entry below.
- **Rationale:** A check at each handoff keeps a device's status from
  carrying over unverified. Trade-off: every handoff adds a check, and
  the same loaner is Confirmed working at one point and pending at the
  next, so the loaner's status must be read with who holds it.
- **Affects:** [VISION.md](VISION.md#business-rules),
  [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: A newly reported issue is Queued

- **Decision:** The issue track is Queued, In progress, Done. A reported
  issue starts as Queued, replacing "Not started".
- **Rationale:** Queued says the issue is waiting its turn with the
  owner, not just that nobody has acted yet. Trade-off: it suggests an
  ordered queue, which the prototype doesn't define yet.
- **Affects:** [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: Owner is the educational audiologist

- **Decision:** The primary user is the educational audiologist, who
  provides oversight and technical management of the district's
  assistive devices. This names the role the earlier entries call the
  "district specialist" or "owner".
- **Rationale:** A concrete role makes the hypothesis and measures
  specific. Trade-off: the audiologist's current tracking practice is
  unverified, because the evidence comes from the school side.
- **Affects:** [VISION.md](VISION.md#customer-context)

## 2026-12-06: Scope is assistive devices generally

- **Decision:** The scope covers district-owned assistive devices
  generally. Assistive listening devices stay the example case, not the
  boundary. This replaces the listening-device anchor in the earlier
  narrowing entry.
- **Rationale:** Keeps the workflow useful beyond one device type.
  Trade-off: an audiologist owner fits hearing devices most closely, so
  the owner role is less precise for other device types.
- **Affects:** [VISION.md](VISION.md#customer-context)

## 2026-12-06: Product hypothesis stated from the owner's side

- **Decision:** The hypothesis is that the audiologist can't see in one
  place where an issue stands between first report and confirmed
  working. If the original device, the loaner, and the school's
  confirmation are tracked separately, the audiologist can tell which
  issues are open and how long each took.
- **Rationale:** Aligns the hypothesis with the desired outcome.
  Trade-off: it remains unvalidated with an audiologist.
- **Affects:** [VISION.md](VISION.md#product-hypothesis)

## 2026-12-06: In transit is a location, not a status

- **Decision:** Add "In transit" as a device location, alongside At
  site, With owner, and At repair facility. The device's status does not
  change while it moves.
- **Rationale:** Keeps location and status separate, per the experience
  principles. Trade-off: time in transit is visible only through
  location history, not as a status duration.
- **Affects:** [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: Status vocabulary is Repaired, Ready for pickup, Confirmed working

- **Decision:** Use three status terms, each marking a different point
  in the handoff between roles. *Repaired*: the specialist considers the
  device fixed. *Ready for pickup*: the device is back at the school and
  has not been checked. *Confirmed working*: the device check passed and
  staff or the student confirmed it. Throughout, "device check" means the
  routine check that staff or the student run.
- **Rationale:** Only the last term is the definition of done, and it
  belongs to someone other than the repairer. "Confirmed working" was
  chosen over "Operational" and "Working" because it states that a person
  confirmed it. Trade-off: it is longer than the alternatives.
- **Affects:** [VISION.md](VISION.md#business-rules)

## 2026-12-06: Loaner returns after the original is confirmed working; location tracked separately

- **Decision:** A loaner is returned only after the original device, or a
  replacement, is confirmed working. Where the device is (at site, with
  the owner, at a repair facility) is tracked separately from its state.
- **Rationale:** Returning the loaner earlier leaves the student with no
  confirmed-working device. "Received" meant different things depending on
  who held the device, so location and state are kept apart. Trade-off:
  more fields to track, and a loaner is held longer.
- **Affects:** [customer-workflow.md](context/customer-workflow.md)

## 2026-12-06: Initial success measures are time to interim and time to resolution

- **Decision:** Two initial success measures: time to interim (first
  report to the loaner confirmed working) and time to resolution (first
  report to the original or a replacement confirmed working). The clock
  starts at the first report to the owner. Open issues are shown as open,
  with their age.
- **Rationale:** The first report is the earliest moment the owner's
  tracker can know about an issue. Trade-off: it undercounts the time
  before staff reached out.
- **Affects:** [VISION.md](VISION.md#initial-success-measures)

## 2026-12-06: Desired outcome is owner-side tracking to confirmed working

- **Decision:** The desired outcome is that the person who owns and
  manages assistive devices, such as a district specialist, can track an
  issue from its first report until the device is confirmed working. The
  owner can also see whether a loaner is in use and whether it has been
  confirmed working, and how long each issue took from first report to
  confirmed working.
  Staff and the student report issues and confirm the device is working.
  The owner is the primary user.
- **Rationale:** The owner needs visibility from first report through
  confirmation. Trade-off: the owner's current tracking workflow still
  needs validation. This measure covers device support timing.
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
- **Rationale:** District-managed assistive listening devices provide a
  focused scenario for testing how staff verify that a loaner or repaired
  device works. Trade-off: the scope excludes general-education devices.
- **Affects:** [VISION.md](VISION.md#customer-context)
