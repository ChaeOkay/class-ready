# Class Ready

Status: Phase 2 — desired outcome defined. Sections marked *Phase N* are
placeholders until that phase.

Evidence and sources: see the [research notes](https://github.com/ChaeOkay/class-ready/blob/main/context/research-notes.md).

## Customer context

K–12 students with disabilities may depend on a district-owned assistive
device, such as a classroom assistive listening microphones, in order to access
instruction. The district educational audiologist oversees and manages technical devices shared across schools.

People involved (roles to be validated):

- **Student**, whose access to instruction depends on the device.
- **Staff who support the student day to day**, who notice the failure
  and keep instruction going.
- **The educational audiologist**, who provides oversight and technical
  management of the district's assistive devices.

**Primary user:** the educational audiologist, who provides oversight
and technical management of the devices (called "the owner" elsewhere in
these documents). Staff and the student report issues and confirm the
device is working.

## Current workflow

**Illustrative scenario using synthetic data.** An assistive listening
 device stops working during class. Staff contact the Education Audiologist to provide a temporary device  replacement while the original is being repaired. The workflow explores how the
Educational Audiologist and Staff members can track working devices. The proposed workflow still needs validation with device owners.

See the [customer workflow](context/customer-workflow.md) for the
illustrative end-to-end flow.

## Product hypothesis

The educational audiologist provides oversight and technical management
of the district's assistive devices. Right now they can't see in one
place where a device issue stands between the first report and the
device being confirmed working. That includes whether the device is
waiting or being repaired, whether a loaner is covering, and whether
anyone at the school has confirmed it works. If the audiologist tracks
the original device, the loaner, and the school's confirmation as
separate things, they can tell which issues are still open and how long
each one took.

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

"Time to restore instructional access," measured two ways:

- **Time to interim:** first original device report to the loaner
  confirmed working at the school.
- **Time to resolution:** first original device report to the original
  device returned and confirmed working at the school.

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
failure through interim plan and loaner to the device confirmed
working, on synthetic data with anonymous identifiers.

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

- Return a loaner only after the original is confirmed working.
- Keep the issue, the original device (its status and its location), and
  the loaner as separate tracks.
- Do not mark the issue Done merely because a loaner was issued; Done
  follows a confirmed-working device.
- The receiver checks a device at every handoff.
- A device that was confirmed working and then fails a check starts the
  same cycle as the original, beginning with Reported. A device that was
  never confirmed working goes back to Repairing.
- Define how unknown compatibility and pending verification behave.

Candidate status vocabulary, from the Phase 1 and 2 discussions:

- **Reported:** staff or the student reported the issue, and the
  original device is not yet being worked on.
- **Repairing:** the educational audiologist is troubleshooting or
  repairing the original device. Its location shows where the work
  happens and where the device is on its way back.
- **Issued, check pending:** the device was handed out to the school, and
  the receiver's device check has not yet run.
- **Returned, check pending:** the device was handed back, by repair to
  the school or by the school to the owner, and the receiver's device
  check has not yet run. Applies to the original and to a loaner.
- **Confirmed working:** the receiver's device check passed. For a device
  that reaches the school, the receiver is staff or the student.

## Interaction states

*Phase 4 draft.* See [interaction states](context/interaction-states.md);
empty, pending, and failure states are still to be finished.

## Acceptance scenarios

*Phase 4.* To be written once rules and states are agreed.

## Analytics

*Phase 4.* Separate product-usage analytics from operational outcome
measures. Candidate operational measures are time to interim and time to
resolution (see Initial success measures); eligible cases, unresolved
cases, reporting periods, and denominators are not yet defined.

## Open questions

Questions that could change the **prototype**:

- How do the student or staff record a passed device check today, if at
  all?
- What ends Repairing, and what moves a device between its sub-states?
- How does time to interim count a loaner that fails its check and
  starts its own cycle?
- How does the owner track issues today, and what does the owner need to
  see to know an issue is open, in repair, waiting at the school, or
  confirmed working?
- While a device is down, who else needs to know its status, and when?
- Does any device-management tool track restored instructional access
  in addition to repair and loaner status? We do not claim it is absent.

Questions and notes about the **evidence**:

**Customer context**

- The evidence is one firsthand recollection from a single setting, and
  the roles above are to be validated. The recollection comes from the
  school side; the owner's view of the workflow is not firsthand. See
  [research notes](context/research-notes.md).
- Does the recollection's pattern recur in other settings?

**Current workflow**

- The steps come from the same recollection. Steps beyond the summary
  are to be confirmed.

**Product hypothesis**

- The audiologist's current tracking practice is unverified; the
  evidence comes from the school side.
- An AI agent suggested the repair-versus-access hypothesis. Whether
  existing tools track this distinction remains open.

**Scope and non-goals**

- Does 34 CFR 300.113 reach remote-microphone systems? The regulation
  names hearing aids and external components of surgically implanted
  medical devices and leaves remote-microphone coverage unresolved
  (<https://sites.ed.gov/idea/regs/b/b/300.113>). Needs a qualified legal
  read; not a basis for any compliance claim.
