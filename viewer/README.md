# Case Viewer

A read-only classroom tool that replays one end-to-end case and shows, for each step, what went in, what decided, and what came out. The design is in [`docs/architecture/CASE_VIEWER_DESIGN.md`](../docs/architecture/CASE_VIEWER_DESIGN.md).

## Use it

1. Open `case_viewer.html` in a browser by double-clicking it. It needs no server and makes no network requests.
2. Pick a case from the list at the top, or choose **Open case file…** to load a `.json` case file from disk.
3. Step through with **Next** and **Back**, or the keys Right arrow, Space, Left arrow, Home and End. Click any block to jump to it.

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

These three were assembled by hand from the Phase 4 gate report in `cocheuno/itsm-e2e-agents`. Record numbers, signals, checks and outcomes are as reported there. The steps are in order, but step times were not measured. They were not produced by an exporter; that is the next piece to build.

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
| `rule` | Optional: `{name, tag, checks, outcome}`; each check is `{name, result, tag, detail}` with `result` `pass`, `fail` or anything else for "not evaluated" |

All text is shown as plain text. The viewer never interprets it as markup.
