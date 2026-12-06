# Class Ready

Status: Phase 1 findings recorded; Phase 2 draft in progress. Sections
marked *Phase N* are placeholders until that phase.

Evidence and sources: see the [research notes](https://github.com/ChaeOkay/class-ready/blob/main/context/research-notes.md).

## Customer context

K–12 students with disabilities may depend on a district-owned assistive
device, such as a classroom assistive listening device, to access
instruction. When that device fails, the person who can repair it is
often off site and managed by the district, not the school.

People involved (roles to be validated):

- **Student**, whose access to instruction depends on the device.
- **Staff who support the student day to day**, who notice the failure
  and keep instruction going.
- **A district specialist** who owns and repairs the device.

**Primary user:** the specialist or owner who manages the devices. Staff
and the student report issues and confirm the device is working.

## Current workflow

1. The device fails during the school day.
2. Staff use workarounds and begin troubleshooting.
3. Staff contact the specialist and arrange a loaner.
4. Access to hearing is severely compromised until the loaner or repair
   arrives.
5. Planned instruction is deferred while staff work to restore access.
6. Staff or the student run the routine device check. When it passes,
   the device is confirmed working.

## Product insight

Repair status, loaner assignment, and the student's instructional access
are different things. A device can be in repair while access is restored,
and a loaner can be assigned while access is still unverified.

Existing device-management practice documents repair and loan tracking:
spare pools, "Out for Repair" statuses, and loaners issued on a ticket
(see [research notes](context/research-notes.md)).

## Desired outcome

*Draft for Phase 2.*

The owner who manages assistive devices, such as a district specialist,
can track an issue from its first report until the device is confirmed
working. The owner can also see whether a loaner is in use and whether
the loaner has been confirmed working, and how long each issue took from
first report to confirmed working.

### Experience principles

- Confirmation comes from the people using the device (staff or the
  student), not from the repair.
- Keep where the device is, what state it is in, and whether a loaner is
  covering as separate things.
- Make waiting visible, separate from repair time.

### Initial success measures

- **Time to interim:** first report to the loaner confirmed working.
- **Time to resolution:** first report to the original or a replacement
  confirmed working.

Issues still open are shown as open, with their age, and are not counted
as resolved. Eligible cases, reporting periods, and denominators are
defined in Phase 4.

### What a prototype can and cannot show

- **Can show (synthetic data):** the states and transitions, the loaner
  alongside the original, early exits, and the two times computed
  correctly, including open issues.
- **Needs real-world validation:** that owners need this tracking, that
  staff would report and confirm reliably, and that downtime actually
  falls. The aim is a tracked path from issue to confirmed working, not
  improved learning.

## Scope and non-goals

*Draft; to be confirmed in Phase 3.*

In scope (candidate): one workflow, from reporting an assistive-device
failure through interim plan and loaner to confirmed access, on
synthetic data with anonymous identifiers.

Non-goals:

- General-education laptop loaner workflows.
- Market sizing, pricing, or business-case claims.
- Compliance or legal determinations.
- Device telemetry or MDM integration.
- Real student data, authentication, or production infrastructure.
- Improving or measuring learning outcomes.

Boundaries for AI collaborators: treat AI suggestions as hypotheses,
cite sources for external claims, and do not invent evidence or
experiences.

Constraints: synthetic data only; six-hour initial build and
presentation budget.

## Business rules

*Phase 4.* Candidate principles to confirm, not yet decided:

- Keep device repair, loaner assignment, and instructional access as
  separate states.
- Do not mark access restored merely because a loaner was assigned.
- Define how unknown compatibility and pending verification behave.

Candidate status vocabulary, from the Phase 1 discussion:

- **Repaired:** the specialist considers the device fixed.
- **Ready for pickup:** the device is back at the school and has not been
  checked by staff or the student.
- **Confirmed working:** the device check passed and staff or the student
  confirmed it.

## Interaction states

*Phase 4.* To define, including empty, pending, and failure states.

## Acceptance scenarios

*Phase 4.* To be written once rules and states are agreed.

## Analytics

*Phase 4.* Separate product-usage analytics from operational outcome
measures. A candidate operational measure is time from first report to the
owner until confirmed working; eligible cases, unresolved cases, reporting
periods, and denominators are not yet defined.

## Open questions

Decisions before Phase 2:

- Accept one recollection as "plausible, unvalidated", or gather an
  outside perspective first?
- Anchor on assistive listening devices only, or assistive devices
  generally?

Questions that could change the **prototype**:

- Staff or the student confirm a passed device check. How is that
  confirmation recorded today, if at all?
- How does the owner track issues today, and what does the owner need to
  see to know an issue is open, in repair, waiting at the school, or
  confirmed working?
- While a device is down, who else needs to know its status, and when?
- Does any device-management tool track restored instructional access
  in addition to repair and loaner status?

Questions and notes about the **evidence**:

Customer context

- The evidence is one firsthand recollection from a single setting, and
  the roles above are to be validated. The recollection comes from the
  school side; the owner's view of the workflow is not firsthand. See
  [research notes](context/research-notes.md).
- Does the recollection's pattern recur in other settings?

Current workflow

- The steps come from the same recollection. Steps beyond the summary
  are to be confirmed.

Product insight

- This is a hypothesis. It was suggested by an AI agent, not drawn from
  the recollection.
- Whether any tool already tracks that a student's access is restored is
  open. We do not claim it is absent.

Scope and non-goals

- Does 34 CFR 300.113 reach remote-microphone systems? The regulation
  names hearing aids and external components of surgically implanted
  medical devices and leaves remote-microphone coverage unresolved
  (<https://sites.ed.gov/idea/regs/b/b/300.113>). Needs a qualified legal
  read; not a basis for any compliance claim.
