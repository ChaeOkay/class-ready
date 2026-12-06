# Interaction states

## Diagrams in Figma

- [Original device states](https://www.figma.com/board/tGablHONQsvo8Skrh4mPoP/Class-Ready---workflow-and-interaction-states?node-id=11-201)
- [Loaner states](https://www.figma.com/board/tGablHONQsvo8Skrh4mPoP/Class-Ready---workflow-and-interaction-states?node-id=11-268)
- [Overview: one issue, three tracks](https://www.figma.com/board/tGablHONQsvo8Skrh4mPoP/Class-Ready---workflow-and-interaction-states?node-id=11-73)

## Who changes what

| Role | Can do |
|---|---|
| Staff or the student | Report an issue. Run the device check and confirm it passed or failed. |
| Owner (educational audiologist) | Mark Repairing and its sub-states, issue a loaner, mark a device or loaner Returned (check pending), and see every issue. |

Whenever a device changes hands, the receiver checks it. Staff or the
student check what comes to the school, and the owner checks what comes
back to the owner.

Open: whether staff and the student can both confirm, and whether the
owner can override a confirmation.

## Who sets each state

- **Original device:** Reported is set by staff or the student.
  Repairing is set by the educational audiologist. Confirmed working is
  the staff or student confirming that the device check passed.
- **Loaner:** the educational audiologist issues the loaner, which sets
  Issued (check pending), and sets Returned (check pending). Confirmed
  working after issue is the staff or student confirming that the device
  check passed.

## States

| Track | States |
|---|---|
| Issue | Queued, In progress, Done |
| Original device | Reported, Repairing, Returned (check pending), Confirmed working |
| Original device, while Repairing | Triage, In-house repair, Off-site repair |
| Location | At site, In transit, With owner, At repair facility |
| Loaner | Confirmed working, Issued (check pending), Confirmed working, Returned (check pending) |

## Original device transitions

- Reported, then Repairing, then Returned (check pending), then
  Confirmed working.
- Fixed remotely or on site, then the device check passes: Repairing
  goes straight to Confirmed working.
- The device check fails: the device is not Confirmed working and the
  issue stays open. It was never confirmed working, so it goes back to
  Repairing.

## Loaner transitions

- Confirmed working, then the educational audiologist issues the loaner:
  Issued (check pending). The device check passes: Confirmed working.
- The loaner is returned only after the original is Confirmed working:
  Returned (check pending).
- The Issued device check fails: the loaner is not Confirmed working. It
  enters the original device cycle at Reported.
- The Returned device check fails: it was Confirmed working before, so it
  goes back to Reported.
- Early exits: if the original is fixed remotely, no loaner is issued. If
  it is fixed on site, any loaner is returned unused.

## Rules that must hold

- A device returning to the school is Confirmed working only after a
  device check that staff or the student confirmed passed.
- An issue is Done only when the original, or a replacement, is
  Confirmed working and any loaner is Returned (check pending).
- A loaner Issued (check pending) is shown as pending, never as working.
- The sub-state while Repairing and the location are separate.

## Views and their states

**Owner's issue list**
- *Empty:* no open issues.
- *Open issue:* shows issue state, original status, location, loaner
  status, and how long it has been open.
- *Waiting:* a received device with no work started is shown as waiting,
  separate from repair time. The waiting threshold is not defined.

**Issue detail**
- *Pending confirmation:* loaner issued or original returned, device
  check not yet confirmed.
- *Failure:* device check failed. The device or loaner does not become
  Confirmed working, and the issue stays open. What happens next depends
  on whether the device was ever confirmed working (see the transitions
  above).
- *Early exit:* fixed remotely or on site. The issue goes straight to
  Done, and any loaner is returned unused.

## Open

- Wording for the failure and waiting states.
- What the owner sees when a loaner's compatibility with the student's
  devices is unknown.
