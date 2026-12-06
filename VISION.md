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
often off site and managed by the district, not the school.

People involved (roles to be validated):

- **Student**, whose access to instruction depends on the device.
- **Staff who support the student day to day**, who notice the failure
  and keep instruction going.
- **The person responsible for the student's plan** (for example a case
  manager), who decides the interim arrangement.
- **A district specialist** who owns and repairs the device.

**Primary user: open decision** (see Open questions).

## Current workflow

1. The device fails during the school day.
2. Staff use workarounds and begin troubleshooting.
3. Staff contact the specialist and arrange a loaner.
4. Access to hearing is severely compromised until the loaner or repair
   arrives.
5. Planned instruction is deferred while staff work to restore access.
6. Staff or the student run a routine device check and confirm it passed.

## Known constraints

- Use synthetic data only.
- Keep the implementation small and time-boxed.

## Open questions

Decisions before advancing:

- Primary user: day-to-day staff, the person responsible for the plan, or
  both with a handoff?
- Accept one recollection as "plausible, unvalidated", or gather an
  outside perspective first?
- Anchor on assistive listening devices only, or assistive devices
  generally?

Questions that could change the **prototype**:

- How is a passed device check recorded today, if at all?
- While access is down, who coordinates the workaround and loaner, and
  who needs to know the student's status?
- Does any device-management tool track restored instructional access
  in addition to repair and loaner status?

Questions and notes about the **evidence**:

Customer context

- The evidence is one firsthand recollection from a single setting, and
  the roles above are to be validated. See
  [research notes](context/research-notes.md).
- Does the recollection's pattern recur in other settings?

Current workflow

- The steps come from the same recollection. Steps beyond the summary
  are to be confirmed.

Starting hypothesis

- Whether any tool already tracks that a student's access is restored is
  open. We do not claim it is absent.

