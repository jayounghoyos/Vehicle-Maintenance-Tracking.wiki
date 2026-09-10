# Vehicle Maintenance Tracking System (MTS)

An internal vehicle maintenance tracking tool for City Logistics Fleet, built in response to RFP-012.

## The problem

The fleet currently tracks service dates in spreadsheets and calendar reminders, and breakdown notes are not recorded consistently. As a result preventive maintenance gets missed, vehicles spend avoidable time out of service, and the people making operational decisions have no history at hand when they need it.

## What the system does

MTS brings the vehicles, their maintenance schedules and the record of the services performed into one place. From those it works out on its own what is overdue or coming up, by comparing the schedule against the log, so nobody has to open a spreadsheet to find out.

## Where to look

**[Backlog](Backlog)** — what each milestone covers, which issues are open, and the four questions still waiting on the client.

**[Architecture](Architecture)** — how the pieces fit together: the API, the web app and the database.

**[Mockups](Mockups)** — the design each screen was built against, and where the source files live.

**[AI usage](AI-usage)** — which tools the team used, for what, and how the output was checked before it reached `main`.

**[Status updates](Status-updates)** — the weekly report to the client, most recent first.

**[Client meetings](Client-meetings)** — what was agreed in each meeting, and which features came out of it.

The code itself is in the [repository](https://github.com/jayounghoyos/Vehicle-Maintenance-Tracking). Two documents there are worth knowing about: [`AGENTS.md`](https://github.com/jayounghoyos/Vehicle-Maintenance-Tracking/blob/main/AGENTS.md), the conventions anyone working on the code follows, and [`docs/design/api_contracts.md`](https://github.com/jayounghoyos/Vehicle-Maintenance-Tracking/blob/main/docs/design/api_contracts.md), how the API is described.