# Class Ready

**Status:** Interactive loaner handoff prototype using synthetic data and a mock API.

## Customer context

Class Ready is for educational audiologists who manage district-owned assistive
listening devices across schools. When a device goes in for repair, the
audiologist needs to know whether the student has a working device at school.

<a name="current-workflow"></a>

Public sources describe how school IT teams track repairs and loaners. Whether
audiologists can already see which devices have passed a check at school remains
open. See the [research notes](context/research-notes.md) and the
[illustrative workflow](context/customer-workflow.md).

## Product hypothesis

Tracking the original device, the loaner, and the result of the school device
check in one view could help audiologists see where access is still interrupted
and how long it took to confirm a working device.

## Desired outcome

At a glance, an audiologist can see which student has a confirmed working device,
which issue still needs action, and how long an open issue has been waiting.

### Experience principles

Keep device location, repair status, and loaner status distinct. Show a loaner
as working only after its check passes. Keep outstanding work visible.

## Scope and non-goals

Start with an open issue and an original device under repair. The audiologist
selects a loaner and records a pass or fail at the school handoff. A failed
check keeps the issue open and lets the audiologist select another loaner.

<a name="what-a-prototype-can-and-cannot-show"></a>

The prototype covers the handoff and re-checks. Reporting, repair, returns, and
issue closure are outside this slice. The demo verifies behavior with synthetic
data. Its effect on actual downtime and learning remains unvalidated.

## Initial success measures

<a name="analytics"></a>

- **Time to interim (prototype):** first report to the first passed check
  on any loaner for that issue.
- **Time to resolution (broader workflow):** first report to the original
  device returned and confirmed working at school.

## Business rules

<a name="interaction-states"></a>

See the [business rules](context/business-rules.md) for the prototype and the
[interaction states](context/interaction-states.md) for the broader workflow.
The [decision log](decisions.md) records the reasoning behind scope and behavior.

<a name="acceptance-scenarios"></a>

**Acceptance example:** A loaner fails its check. A replacement passes two hours
after the original report. The issue shows two hours to interim, and the
original remains under repair. See the [acceptance criteria](context/acceptance-criteria.md).

## Open questions

How do audiologists track this today, and would seeing the latest passed or
failed check alongside the repair change what they do next?
