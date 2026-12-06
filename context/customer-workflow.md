# Customer workflow

## Diagrams in Figma

- [Overview: one issue, three tracks](https://www.figma.com/board/tGablHONQsvo8Skrh4mPoP/Class-Ready---workflow-and-interaction-states?node-id=11-73)
- [Original device states](https://www.figma.com/board/tGablHONQsvo8Skrh4mPoP/Class-Ready---workflow-and-interaction-states?node-id=11-201)
- [Loaner states](https://www.figma.com/board/tGablHONQsvo8Skrh4mPoP/Class-Ready---workflow-and-interaction-states?node-id=11-268)

## Three tracks

Each issue is tracked on three tracks at once, with a location for the
original device.

- **Issue:** Queued, In progress, Done.
- **Original device:** Reported, Repairing, Returned (check pending),
  Confirmed working.
- **Loaner:** Confirmed working, Issued (check pending), Confirmed
  working, Returned (check pending). While the original is away, the
  student has access through the confirmed-working loaner.
- **Location of the original device:** At site, In transit, With owner,
  At repair facility. In transit is a location, not a status. The
  original keeps its status while it moves.

## Happy path: hardware repair with a loaner

| Issue | Original device: Status | Original device: Location | Loaner |
|---|---|---|---|
| Queued | Reported | At site | Confirmed working |
| In progress | Repairing | At site | Issued, check pending |
| In progress | Repairing | In transit | Confirmed working |
| In progress | Repairing | With owner | Confirmed working |
| In progress | Repairing | At repair facility | Confirmed working |
| In progress | Repairing | With owner | Confirmed working |
| In progress | Repairing | In transit | Confirmed working |
| In progress | Returned, check pending | At site | Confirmed working |
| Done | Confirmed working | At site | Returned, check pending |

Whenever a device changes hands, the receiver checks it. A loaner is
checked when the owner receives it, which is why it starts as Confirmed
working. It is checked again when the school receives it, so it shows
"check pending" until that check passes. Once it passes, the loaner is
returned only after the original is confirmed working, so from then on
there is always a confirmed-working device. When the loaner comes back,
the owner checks it, so it shows "Returned, check pending" until that
check passes.

## Repairing Sub-State Options

Triage, In-house repair, Off-site repair.

## Early exits

- **Fixed remotely:** the original goes from Repairing straight to
  Confirmed working, and no loaner is issued.
- **Fixed on site:** any loaner is returned unused.

In both cases the issue goes to Done.

## Patterns the model must allow

- The owner can receive a device and be unable to work on it for a
  while. Time spent waiting should be visible, separate from repair time.
- A loaner can be left at the school without the owner testing it. The
  student or staff confirm it is working, not the owner.

## Milestones and durations

Milestones: the clock starts at first report; interim is the loaner
confirmed working; resolution is the original confirmed working;
closure is the loaner returned and the issue Done.

- **Time to interim:** first original device report to the loaner
  confirmed working at the school.
- **Time to resolution:** first original device report to the original
  device returned and confirmed working at the school.
