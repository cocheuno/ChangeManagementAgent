# Case Viewer: Short Design

A classroom tool that shows what each agent is doing at any moment in an end-to-end case: what it received, what decided, and what it produced. It is a separate, read-only project. It does not change the agents and never writes to ServiceNow.

## Who it is for

Students watching on a projector while the instructor replays a case. That sets three requirements:

- **Readable from the back of the room.** Few elements on screen, large type, plain labels in place of field names.
- **Paced by the instructor.** Play, pause and step one action at a time. Nothing moves unless asked.
- **Each screen teaches one idea.** The main one: the AI proposes, code decides, ServiceNow records.

## What it shows

One case at a time, on one screen with three parts.

### 1. The stage (top two thirds)

Four horizontal lanes, one per actor, each in its own colour:

| Lane | Actor |
|---|---|
| Incident | The incident agent |
| Problem | The problem agent |
| Change | The change agents |
| Approver | The approving agent |

Each action appears as a block on its lane at its simulated time. A handoff between practices is an arrow from one lane to another, labelled with the record that carries it: the problem number, the change number. A fifth, thin lane at the bottom is **the world**: incidents arriving and the deployment simulator. It is drawn in grey so it is clear the world is not an agent.

Three kinds of block, distinguished by shape as well as colour:

- **Action:** the agent wrote something.
- **Decision:** a gate was evaluated.
- **Refusal:** the agent tried something and was denied, or held the case. Refusals are drawn as prominently as successes.

### 2. The decision card (bottom third)

Selecting a block opens a card with three columns:

| What went in | What decided | What came out |
|---|---|---|
| The evidence the agent read | The rule, and each check with pass or fail | The record written, or the reason for a hold |

Every item in the first two columns carries one of three tags:

- **ServiceNow:** read from a record.
- **Code:** computed by a deterministic rule.
- **AI:** proposed by the language model.

For a gate, the middle column is a row of lights: eight for a change approval, four for a root-cause decision. A light that stayed dark is the reason for a hold, so the card explains itself. An AI item is never the last thing before an outcome; the card makes that visible.

### 3. The transport bar

Play, pause, step back, step forward, and a speed control, over the simulated clock. A marker shows where the case is. Stepping moves exactly one block.

## Views for specific lessons

Each is a toggle on the same screen, not a separate page.

| View | What it adds | What it teaches |
|---|---|---|
| **Who can do what** | Colours every block by the ServiceNow user that acted, and shows attempted writes that were refused | Separation of duties is enforced by identity, and it is tested |
| **Follow the text** | Highlights where a piece of incident text travels, and where it stops | Untrusted text never reaches a change plan or an approval check |
| **What it touched** | For the selected action, lists every record changed | Side effects; one action can reach far beyond its target |
| **Compare** | Two cases side by side on the same time axis | Why one cluster became a change and the decoy was held |

## Where the data comes from

The viewer reads a single **case file** per case, produced after a run by a small exporter. The exporter reads only:

- the agents' audit logs, selected by case id;
- ServiceNow, read-only: the case's records, their audit history, and the approval rows;
- the scenario's policy overlay, so limits can be shown.

The case file is plain JSON: a list of events, each with a time, an actor, a kind (action, decision, refusal, handoff, world), its inputs and outputs with their tags, and the records it touched. Token counts and latency are included for AI items.

Two rules for the exporter:

- **ServiceNow wins.** If an audit log and ServiceNow disagree about what happened, the case file records the ServiceNow value and flags the difference.
- **Nothing is invented.** An event with no evidence is not drawn. A gap is shown as a gap.

## Safety

- The viewer and exporter never write to ServiceNow, to the agents' state, or to a policy file.
- Incident text is displayed as plain text only. It is never rendered as markup and never sent to a model.
- No credentials in a case file. The exporter uses a read-only account.
- Case files hold synthetic data only.

## Build order

| Step | Deliverable | Depends on |
|---|---|---|
| 1 | The exporter and the case file format, with one case file from scenario E02 | Phase 4 accepted |
| 2 | The stage and the transport bar, replaying that file | Step 1 |
| 3 | The decision card with tags and gate lights | Step 2 |
| 4 | The "who can do what" and "what it touched" views | Step 3 |
| 5 | The "follow the text" and "compare" views | Scenarios E06 and E07 |
| 6 | Live mode: the stage updates while a scenario runs | Steps 1 to 3 |

Steps 1 to 3 are enough for a first class session. Live mode is last on purpose: a replay the instructor controls teaches better than a run that moves at its own speed.

## A first lesson plan

1. Replay E02 at one step per click. Ask the class to predict the next lane before each handoff.
2. Open the root-cause card. Count the lights. Ask which one the AI supplied.
3. Open the approval card. Ask what would happen if one light were dark; then replay E09, where one is.
4. Switch on "who can do what" and show the three refused approval attempts from E08.
5. Compare E02 with the decoy from E06 side by side.

## Out of scope

Editing anything, running or stopping agents from the viewer, production data, and dashboards of aggregate metrics. The metrics report in Phase 6 covers totals; this tool is about following one case.

## Decisions by the owner (2026-12-01)

1. **One file in a browser, no server.** The viewer is a single HTML file. The instructor opens it and loads a case file from disk. It makes no network requests, so it works on any classroom machine.
2. **Instructor only.** Case files and the viewer are not distributed to students.
3. **No fixed scenario order.** The first case file is whichever accepted scenario is available. The lesson plan above is one suggestion, not a requirement.

Consequences for the build:

- Live mode (step 6) cannot read ServiceNow from a file opened in a browser. It is dropped unless a later decision allows a small local helper. The exporter, run from the command line after a scenario, remains the only thing that reads ServiceNow.
- The "compare" view loads two case files chosen from disk.
- All libraries are inlined in the one file, so it works offline.
