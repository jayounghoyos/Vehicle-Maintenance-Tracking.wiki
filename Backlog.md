# Backlog

Where each milestone stands, which issue covers what, and what is waiting on somebody outside the team. Issue numbers link to the repository; a milestone is only closed once its issues are.

## Milestones

### M1 — Vehicle profiles · done

Vehicle records with make, model, year, odometer, status and photos. Authentication with role-based permissions on both the API and the screens. Issues #1, #2, #12 and #14 closed.

### M2 — Planned maintenance schedule · done

Maintenance rules per vehicle and task, repeating every N days, every N kilometres or both, with a task catalog per organization. Next due is recalculated whenever a service is logged. #15 closed by PR #52; the column alignment and row navigation followed in PR #57. Open: #11 and #13, both waiting on the client.

### M3 — Service event log · in progress

The service log screen, logging a service with photos to Cloudinary, and a vehicle's own history in its detail panel. #40 and #18 closed. Open: #16, #39, #41 and #8. #39 is the real gap — a service event records who entered it, not who carried out the work. TBD: owner.

### M4 — Overdue view + final QA/demo · in progress

The overdue view, the dashboard banner and the reports screen behind its own permission. #17 closed by PR #55. Open: #6, #7. TBD: whether the QA and demo half of this milestone is considered done.

## User stories

| Story | Issue | State |
| --- | --- | --- |
| US-01 — Register a vehicle | #14 | Done |
| US-02 — Define a maintenance schedule | #15 | Done |
| US-03 — Log a service event | #16 | Open |
| US-04 — View overdue maintenance | #17 | Done |
| US-05 — View a vehicle's maintenance history | #18 | Done |

## Waiting on the client

Four questions the team cannot answer on its own. Each one has a behaviour shipped in the meantime, so nothing is blocked; the note says what would change if the answer differs.

**#11 — Which interval wins when days and kilometres disagree.** A rule can carry both. The screen shows both and the due date is worked out from the day interval only. If the client wants distance to win, the calculation changes, not the data.

**#13 — What counts as overdue and as due soon.** Currently overdue is a due date in the past and due soon is within fourteen days. Only the thresholds would move.

**#38 — Where service photos are stored.** Cloudinary, chosen for the proof of concept. Moving to another provider touches the upload path, not the schema.

**#50 — Deleting a schedule with history.** Refused today. `schedule_id` is nullable, so detaching the events and deleting the rule is equally available, as is retiring the rule instead. Whichever is chosen changes what a vehicle's history reads like afterwards.

## Out of scope

Agreed at proposal time and recorded so the boundary is visible rather than implied.

**#9 — Single fleet team, basic service events.** One organization per workspace, no cross-fleet reporting.

**#10 — No telematics.** Odometer readings are entered by a person; the system does not talk to a vehicle.