# Acceptance criteria

Status: **revision 5, draft for review: no "check pending".** Covers the built
slice only (see [business-rules.md](business-rules.md)). Each story gets an
automated acceptance test in `tests/acceptance/` that carries the same ID. Data
is synthetic.

## Personas

- **Educational audiologist** (the owner, and the primary user): oversees the
  district's assistive devices. The prototype acts as this persona.
- **School staff or student**: can record a re-check through the API, for a
  later feature that moves checks to them.

## Starting point

Unless a story says otherwise: issue A-101, a cochlear implant boot. The issue
is In progress, first reported 1 hour ago. The original device is Repairing,
in-house repair, At site. No loaner is issued yet. The central office has
loaners of the same device type available.

## Stories

### LC-01 Issue a loaner that works

**As** an educational audiologist, **I want** to select a loaner at the school
and record that its device check passed, **so that** the issue shows the
student has a working device and how long it took.

- *When* I select a loaner and record "Device check passed", *then* the loaner
  shows Confirmed working and time to interim shows 1 hour.
- *And* the issue is still In progress, the original device is unchanged, and
  the activity shows the loaner issued and the check passed.

### LC-02 Record a failed check at the handoff

**As** an educational audiologist, **I want** to record that the loaner's check
failed, **so that** the missing hearing access stays visible and the loaner
goes to repair.

- *When* I select a loaner and record "Device check failed", *then* the loaner
  shows Check failed, with a new repair issue number and the central office as
  its home site.
- *And* no time to interim is shown, the issue stays In progress, the original
  device is unchanged, the failure is in the activity, and I can select another
  loaner.

### LC-03 Select another loaner after a failure

**As** an educational audiologist, **I want** to select another loaner of the
same device type after a failure, **so that** the student can get a working
device.

- *Given* Check failed, *when* I select another loaner and record "Device check
  passed", *then* it shows Confirmed working.
- *And* the failed loaner stays in the activity.

### LC-04 Measure time to interim from the first report

**As** an educational audiologist, **I want** time to interim to run from the
first report to the first passed check, **so that** a failed loaner does not
hide how long the student waited.

- *Given* an issue first reported 6 hours ago, whose first loaner failed 5 hours
  ago and whose replacement passed 4 hours ago, *then* time to interim is
  2 hours, from the first report and not from the replacement.

### LC-05 Re-check a working loaner

**As** an educational audiologist, **I want** to record another check on a
loaner that is already working, **so that** the activity shows each check.

- *Given* the loaner is Confirmed working, *when* I record another passed
  check, *then* it stays Confirmed working, time to interim is unchanged, and
  the activity has both checks.
- *When* I record a failed check instead, *then* the loaner shows Check failed
  as in LC-02, and the measured time to interim is unchanged.

### LC-06 See how long an issue has been open

**As** an educational audiologist, **I want** an issue with no passed check to
show its age, **so that** an open issue is never shown as a measured time.

- *Given* no loaner has passed, *then* the issue shows how long it has been
  open and no time to interim.

### LC-07 Select only a suitable loaner, and only when one is needed

**As** an educational audiologist, **I want** to see only loaners of the right
device type, and only when the issue needs one, **so that** a working loaner is
not replaced by mistake.

- *Then* the list offers only available loaners of the issue's device type, and
  says so if there are none.
- *And* the API rejects issuing a loaner while the loaner is Confirmed working,
  or when staff or the student try it, and changes nothing.

### LC-08 Let staff and the student record a re-check

**As** school staff or a student, **I want** to record a device check on a
working loaner, **so that** checks can later move from the owner to the school.

- *Then* the API accepts a re-check from either, and the activity attributes it
  to them.

### LC-09 Recover from empty, loading and failure states

**As** an educational audiologist, **I want** clear messages when there is
nothing to show, when something is loading, and when something fails, **so
that** I know what is true and what to do.

- The list shows a loading state, an empty state when no issues are open, and a
  failure state with a retry.
- If saving fails, nothing changes, the message says so, and the buttons are
  available again.

### LC-10 Keep closed issues out of the open list

**As** an educational audiologist, **I want** a Done issue to leave the open
list and refuse new loaners and checks, **so that** the list shows only work
that is open.

### LC-11 Follow a device link

**As** an educational audiologist, **I want** device identifiers to be links,
**so that** the full device page can be added later.

- *Then* a device identifier links to a page that says the device page is not
  part of this prototype.

## Not verified by these tests

Loaners whose compatibility with the student's devices is unknown (assumed
settled; see [business-rules.md](business-rules.md#assumptions)), the
pending-check state (not built), real staff and student behaviour,
screen-reader use, real devices and data, and any effect on learning. The
prototype shows the rules working on synthetic data only.
