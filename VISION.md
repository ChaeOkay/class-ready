# Class Ready

Status: Phase 1 — Problem discovery (findings drafted, not yet agreed)

Evidence and sources: see the [research notes](https://github.com/ChaeOkay/class-ready/blob/main/context/research-notes.md).

## Purpose

Explore how K–12 teams restore instructional access when a
district-owned assistive device used by a student with a disability
stops working, with assistive listening devices as the anchor case.

## Starting hypothesis

Device repair status and instructional access status may need to be
tracked separately.

This is a hypothesis to investigate, not a validated requirement. It was
suggested by an AI agent, not drawn from firsthand observation.

## Customer context

K–12 students with disabilities may depend on a district-owned assistive
device, such as a classroom assistive listening device, to access
instruction. When that device fails, the person who can repair it is
may work off site in a district role.

People involved (roles to be validated):

- **Student**, whose access to instruction depends on the device.
- **Staff who support the student day to day**, who notice the failure
  and keep instruction going.
- **The person responsible for the student's plan** (for example a case
  manager), who decides the interim arrangement.
- **A district specialist** who owns and repairs the device.

**Primary user: open decision** (see Open questions).

## Current workflow

**Illustrative scenario using synthetic data.** An assistive listening
 device stops working during class. Staff coordinate a temporary device
 while the original is being repaired. The workflow explores how the
 device owner can tell whether the temporary device has been confirmed
 working. The proposed workflow still needs validation with device owners.

## Known constraints

- Use synthetic data only.
- Keep the implementation small and time-boxed.

## Open questions

Decisions before advancing:

- Primary user: day-to-day staff, the person responsible for the plan, or
  both with a handoff?
- Anchor on assistive listening devices only, or assistive devices
  generally?

Questions that could change the **prototype**:

- How is a passed device check recorded today, if at all?
- While access is down, who coordinates the workaround and loaner, and
  who needs to know the student's status?
- Does any device-management tool track restored instructional access
  in addition to repair and loaner status?

Questions and notes about the **evidence**:

- Validate the proposed workflow and role responsibilities with device
  owners and school staff. See [research notes](context/research-notes.md).
- An AI agent suggested the repair-versus-access hypothesis. Whether
  existing tools track this distinction remains open.
