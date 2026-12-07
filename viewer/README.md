# Case Viewer

A read-only classroom tool that replays one end-to-end case and shows, for each step, what went in, what decided, and what came out. The design is in [`docs/architecture/CASE_VIEWER_DESIGN.md`](../docs/architecture/CASE_VIEWER_DESIGN.md).

## Use it

1. Open `case_viewer.html` in a browser by double-clicking it. It needs no server and makes no network requests.
2. Pick a case from the list at the top, or choose **Open case file…** to load a `.json` case file from disk.
3. Step through with **Next** and **Back**, or the keys Right arrow, Space, Left arrow, Home and End. Click any block to jump to it.

## Plain English

Case files carry the agents' own codes and ServiceNow's field values, such as `rca_unconfirmed`, `conflict_freeze_lead`, `state -4` or `CI`. The viewer rewords these into plain English as it displays them: "the cause could not be confirmed", "No scheduling clash, no change freeze, and enough notice", "state Assess (first approval)", "component".

- Hover over reworded text to see the original term.
- **Show original terms**, in the top right, switches the rewording off, for when you want the class to see exactly what was recorded.
- Follow finds a step whether you type the plain wording or the original code.
- The case file is never changed. The rewording is a list near the top of the script in `case_viewer.html`, named `GLOSSARY`; add a line there for any term that still reads badly. A code the list does not know is shown with its underscores turned into spaces.

## Three tools

| Tool | How to use it | What it shows |
|---|---|---|
| **Follow** | Type any text in the Follow box, click a record number under a step's title, or click "follow this text" beside an incident's description | Every step that contains that text is outlined and the rest fade. A bar lists the steps and lanes where it appears and where it was last seen |
| **Records read and written** | Shown under each step's title | The incident, problem, article and change numbers that step read or wrote. Click one to follow it |
| **Compare with** | Choose a second case | A summary table of both cases and both stages on one screen. The first case is stepped through; the second is shown complete, and its blocks can be clicked |

Several case files can be opened at once. A case that carries a list of discrepancies shows it under its title: these are places where an agent's log and ServiceNow disagreed, and the viewer shows what ServiceNow recorded.

A lesson plan built on these tools is in [`docs/CASE_VIEWER_LESSON_PLAN.md`](../docs/CASE_VIEWER_LESSON_PLAN.md).

## Reading the screen

| On screen | Meaning |
|---|---|
| A lane | One actor: the incident, problem, change or approving agent. The grey lane is the simulated world, not an agent |
| Rounded box | An agent did something |
| Double oval | A decision gate |
| Red striped box | A hold or a refusal |
| Arrow | A handoff from one practice to another |
| Tag **ServiceNow** | Read from, or written to, a ServiceNow record |
| Tag **Code** | Computed by a fixed rule |
| Tag **AI** | Proposed by the language model |
| Green, red or grey light | A check passed, failed, or could not be evaluated |

## The sample cases

`case_viewer.html` has three cases built in, also saved under `cases/`:

- **E02:** recurring incidents become a problem, then a change that an agent approves.
- **E09:** one piece of evidence cannot be read, so the approver holds.
- **E11:** the evidence disagrees, so no cause is confirmed.

These three were assembled by hand from the Phase 4 gate report in `cocheuno/itsm-e2e-agents`. Record numbers, signals, checks and outcomes are as reported there. The steps are in order, but step times were not measured. They were not produced by the exporter. Real case files come from `e2e scenario run <scenario> --export` in `cocheuno/itsm-e2e-agents`.

## Case file format

A JSON object with `title`, an optional `note`, and a list of `events`. Each event has:

| Field | Meaning |
|---|---|
| `id` | Unique within the file |
| `lane` | `incident`, `problem`, `change`, `approver` or `world` |
| `kind` | `action`, `decision`, `refusal` or `world` |
| `title` | The step's heading |
| `user`, `when` | Optional: the ServiceNow user, and the simulated time |
| `handoff_from` | Optional: the `id` of the event this one was handed from |
| `inputs`, `outputs` | Lists of `{label, value, tag}`; `tag` is `servicenow`, `code` or `ai` |
| `discrepancies` | Optional, top level: a list of text lines |
| `rule` | Optional: `{name, tag, checks, outcome}`; each check is `{name, result, tag, detail}` with `result` `pass`, `fail` or anything else for "not evaluated" |

All text is shown as plain text. The viewer never interprets it as markup.
