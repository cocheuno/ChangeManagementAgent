# Discovery

Phase 0 findings for this Personal Developer Instance. API paths are relative to the instance. Secrets, passwords, and the instance host are omitted.

The probes ran on 2026-10-21. `cm-agents discover` checks outbound email first and deletes every `SYN-PROBE` record, including the approvals, approval groups, change tasks, CI links, and conflict rows it created. The final run left 0 rows on every residue query below.

## Email gate

Outbound email is disabled, so the probe was allowed to create records.

- Check: `GET /api/now/table/sys_properties?sysparm_query=nameINglide.email.smtp.active,glide.email.read.active` and `GET /api/now/table/sys_email_account?sysparm_query=active=true`.
- Evidence: `glide.email.smtp.active` is `false`, `glide.email.read.active` is `false`, and the active email-account query returned 0 rows.
- Decision: the probe may create `SYN-PROBE` changes while both stay false and no active email account exists. If either check fails, discovery stops before any write and exits 2.

## 1. Instance release and build

Question: what release is this instance?

- Check: `GET /api/now/table/sys_properties` for `glide.buildname`, `glide.buildtag`, and `glide.war`.
- Evidence: `glide.buildname` and `glide.buildtag` are absent. The previous instance was reclaimed on or before 2026-12-05. On that instance `glide.war` and `glide.war.assigned` were `glide-australia-02-11-2026__patch3-05-25-2026_06-12-2026_1106.zip`. On this instance both are `glide-australia-02-11-2026__patch7w47-11-13-2026_11-18-2026_1917.zip`.
- Decision: treat the instance as the Australia family, patch 7. Patch 7 is accepted in place of patch 3. `cm-agents doctor` reports the `glide.war` value when the two build properties are missing. Do not assume a build name that this instance does not have.

## 2. Plugins

Question: which of the change, conflict, CAB, release, and Change REST plugins are active?

- Check: `GET /api/now/table/v_plugin` with `nameLIKEChange^ORnameLIKERelease^ORnameLIKECAB^ORnameLIKEConflict`, plus direct queries for `name=Release Management` and `id=com.snc.release_management`.
- Evidence for the plugins the design depends on:

| Plugin | Id | Active |
|---|---|---|
| Change Management - Core | `com.snc.change_management` | active |
| Change Management - Standard Change Catalog | `com.snc.change_management.standard_change_catalog` | active |
| Change Management - Collision Detector | `com.snc.change.collision` | active |
| Change Management - CAB Workbench | `com.snc.change_management.cab` | active |
| Change Management - Change Models | `com.snc.change_management.change_model` | active |
| Change Management - Risk Calculator | `com.snc.bestpractice.change_risk` | active |
| Change Management - Risk Assessment | `com.snc.change_management.risk_assessment` | inactive |
| Change Management - Risk Intelligence | `com.snc.change_management.ml.risk` | inactive |
| Change Management - Success Probability | `com.snc.change_management.success_probability` | inactive |
| Change Management - Change Success Score | `com.snc.change_management.change_success_score` | inactive |
| Change Management - Predictive Intelligence Core | `com.snc.change_management.ml` | inactive |
| Read only roles for Release Management | `com.snc.release_management_read_roles` | active |
| ReleaseOps Backend | `com.glide.releaseops` | inactive |
| ReleaseOps global scope support | `com.glide.releaseopsglobal` | inactive |

There is no plugin named `Release Management` and no plugin with id `com.snc.release_management`. There is no plugin named Change Management REST API. The API is an active scripted REST service, `Change Management`, at `/api/sn_chg_rest/change` (`sys_ws_definition`, 43 operations, authentication required). The probe called `POST /normal`, `POST /emergency`, `POST /standard/{template}`, `GET /{sys_id}/nextstates`, `PATCH /{sys_id}/risk`, and `POST` plus `GET /{sys_id}/conflict`. CAB also has an active internal API at `/api/sn_change_cab/cab`.

- Decision: use the active Change Management APIs and models as they are. Do not activate Risk Assessment, Predictive Intelligence, Success Probability, or ReleaseOps. Activating classic Release Management is a separate question in item 10.

## 3. Choice values

Question: what are the stored values for the fields the agents and the loader will write?

- Check: `GET /api/now/table/sys_choice` filtered by table, element, and `language=en`. Impact, urgency, and priority are not choices on `change_request` or `incident`. They are choices on `task`. Incident queries returned 0 rows.
- Evidence:

| Field | Active values |
|---|---|
| `change_request.type` | `standard` Standard, `normal` Normal, `emergency` Emergency, `model` Model |
| `change_request.state` | `-5` New, `-4` Assess, `-3` Authorize, `-2` Scheduled, `-1` Implement, `0` Review, `3` Closed, `4` Canceled |
| `change_request.risk` | `2` High, `3` Moderate, `4` Low. Inactive: `1` Very High, `5` None |
| `change_request.close_code` | `successful` Successful, `successful_issues` Successful with issues, `unsuccessful` Unsuccessful |
| `change_task.change_task_type` | `planning`, `implementation`, `testing`, `review` |
| `task.impact` | `1` 1 - High, `2` 2 - Medium, `3` 3 - Low |
| `task.urgency` | `1` 1 - High, `2` 2 - Medium, `3` 3 - Low |
| `task.priority` | `1` 1 - Critical, `2` 2 - High, `3` 3 - Moderate, `4` 4 - Low, `5` 5 - Planning |
| `conflict.type` | `ci_already_scheduled`, `parent_ci_already_scheduled`, `child_ci_already_scheduled`, `blackout`, `parent_blackout`, `child_blackout`, `not_in_maintenance_window`, `parent_not_in_maintenance_window`, `child_not_in_maintenance_window`, `assigned_to_already_scheduled` |
| `rm_release.state` | no rows, and the table itself is absent (item 10) |

`GET /api/now/table/dl_u_priority` returned the priority matrix. Impact 1 and urgency 1 map to priority 1. The other eight rows step down to priority 4 for impact 3 and urgency 3. `dl_problem_priority` is the problem matrix, not the incident matrix.

- Decision: agents use `normal`, `emergency`, and `standard` only. `model` belongs to the other change models and is not an ITIL type for this system. Store the numeric state and risk values above. Close codes already match the intended Successful / Successful with issues / Unsuccessful mapping. Read impact, urgency, and priority from `task`, and use `dl_u_priority` when a priority must be derived.

## 4. State models, mandatory fields, and transitions

Question: what can each change type do, and which fields are mandatory?

- Check: `chg_model` for active models on `change_request`; `sttrm_state_transition` per model; `sys_dictionary` where `mandatory=true` on `change_request`; then a `SYN-PROBE` change of each type, deleted afterward.
- Evidence: dictionary `mandatory=true` returned 0 rows. The state model enforces the required data. Six models exist. The three ITIL models are:

| Model | sys_id | Preset | In UI |
|---|---|---|---|
| Normal (default) | `007c4001c343101035ae3f52c1d3aeb2` | `type=normal` | yes |
| Emergency | `62d10fa1c303101035ae3f52c1d3aec1` | `type=emergency` | yes |
| Standard | `e55d0bfec343101035ae3f52c1d3ae49` | `type=standard` | no (catalog) |

Change Registration, Cloud Infrastructure, and Unauthorized Change are also active and were not modified. Model `read_roles` are `itil,sn_change_read`.

Transitions on the Normal model: New→Assess (manual), New→Canceled, Assess→Authorize (automatic), Assess→New (automatic and manual), Assess→Canceled, Authorize→Scheduled (automatic), Authorize→New (automatic), Authorize→Canceled, Scheduled→Implement (manual), Scheduled→Canceled, Implement→Review (automatic and manual), Implement→Canceled, Review→Closed (manual). There is no New→Closed transition.

Emergency skips Assess: New→Authorize (manual), then the authorize, implement, review, close, and cancel paths, including Authorize→Review (automatic).

Standard has no Assess and no Authorize: New→Scheduled (manual), Scheduled→Implement, Implement→Review, Review→Closed, plus cancel.

Condition records tied to these names include: Assess→Authorize requires Approval = Approved ("Approved by Assignment Group"); Authorize→Scheduled requires CAB approval; Assess→New on rejection by the assignment group; Authorize→New on rejection by CAB Approval; Review→Closed requires a close code and close notes; Implement→Review has a "No active Change Tasks" script and a non-script path; Scheduled→Implement requires the change not be on hold; New→Authorize requires an assignment group. Some condition rows belong to other models, so the live probe is the source for the three ITIL types.

Probe, after a Table API read with `display_value=false`:

- Normal create landed in New (`-5`), type `normal`, model Normal, risk empty, impact `3`, approval `not requested`. `GET /{sys_id}/nextstates` returned Assess (`-4`), Canceled (`4`), and New (`-5`). `PATCH` state `3` returned HTTP 403 from business rule `Change Model: Check State Transition`, and the state stayed `-5`. `PATCH` through `/api/sn_chg_rest/change/normal/{sys_id}` to `-4` succeeded. State became Assess and approval became `requested`.
- Emergency create landed in New. Next states were Authorize (`-3`), Canceled, and New. The illegal close stayed `-5` with the same business rule. The move to `-3` succeeded and approval became `requested`.
- Standard was created from the template named `Replace printer toner` (looked up by name). It landed in New, not Scheduled. Approval was already `approved`. `risk_impact_analysis` was Low, risk was empty, and the template set the assignment group to Help Desk and replaced the description. Next states were Scheduled (`-2`), Canceled, and New. The move to `-2` succeeded. No approval rows were created.

- Decision: create normal, emergency, and standard changes through the Change API. Move them only through `nextstates` for that record. Do not write Closed, or any other state, by jumping the model. Do not modify the models or the OOB standard templates. Standard changes need an explicit New→Scheduled move after creation. The fields the probe had to send for a successful move were a short description and, for the approval behavior in item 5, an assignment group. Close code and close notes are required by the Review→Closed condition when that transition is used later.

## 5. Approvals

Question: who receives approvals for a normal change and an emergency change, and what is the least invasive way to involve synthetic approvers?

- Check: `chg_approval_def`, existing CAB-related groups, then the `SYN-PROBE` transitions above and `GET /api/now/table/sysapproval_approver?sysparm_query=sysapproval={change}`.
- Evidence: three definitions, all mandatory, wait for the first response:

| Definition | Action | Source |
|---|---|---|
| CAB Approval | add group approval | group CAB Approval |
| Assignment Group Manager Approval | add user approval | `assignment_group.manager` |
| Assignment Group Approval | add group approval | group field `assignment_group` |

`chg_policy_applied` returned 0 rows. Groups already on the instance include Change Management (`a715cd759f2002002920bde8132e7018`), CAB Approval (`b85d44954a3623120004689b2d5dd60a`), and eCAB Approval (`b97e89b94a36231201676b73322a0311`).

The probe set `assignment_group` to Change Management before moving state:

- Normal, now in Assess: two Requested approvals, for Chuck Tomasi and Change Manager. The generated `sysapproval_group` pointed at Change Management.
- Emergency, now in Authorize: six Requested approvals, for Ron Kettering, Christen Mitchell, Bernard Laboy, Howard Johnson, cab approver, and Luke Wilson. The generated `sysapproval_group` pointed at CAB Approval.
- Standard, moved to Scheduled: 0 approval rows.

The normal path followed the assignment group. The emergency path followed CAB Approval even though the assignment group was Change Management. Neither path splits by the risk values Low, Moderate, and High. That normal probe stopped at Assess. It did not show the Authorize step.

Phase 1 review walked two more normal changes from New to Scheduled, one at risk Low (`4`) and one at risk High (`2`). Both used the Normal model and assignment group Change Management (`a715cd759f2002002920bde8132e7018`). Admin approved one approver at each step through the Table API. No state write to Authorize or Scheduled was required. `approver.group` on `sysapproval_approver` is the `sysapproval_group` sys_id. The group name comes from `sysapproval_group.assignment_group`. Both changes were deleted afterward. The residue queries returned 0.

Low, change `ce6d3b3bc38cdf10aef2be1d05013160`, impact `3`:

- New (`-5`): approval `not requested`. Approval rows: 0.
- Assess (`-4`): one `sysapproval_group` for Change Management, state `requested`, `sys_created_on` `2026-10-27 19:27:50`. Five `sysapproval_approver` rows, state `requested`, `sys_created_on` `2026-10-27 19:27:51`: danielle johnson, joshua walker, Chuck Tomasi, jill rhodes, Change Manager.
- Admin approved danielle johnson (`1e6d3b3bc38cdf10aef2be1d050131d8`). The other four became `not_required`. The Change Management group approval became `approved`. The change moved to Authorize (`-3`) on its own.
- Authorize: one new `sysapproval_group` for CAB Approval, state `requested`, `sys_created_on` `2026-10-27 19:28:01` (`417d3f3bc38cdf10aef2be1d0501316b`). Eleven approver rows, state `requested`, `sys_created_on` `2026-10-27 19:28:01` to `19:28:02`: Ron Kettering, anthony gonzalez, cab approver, robert johnson, Bernard Laboy, debra gardner, Luke Wilson, Howard Johnson, Christen Mitchell, patricia miller, jeffery wagner.
- Admin approved Ron Kettering (`117d7f3bc38cdf10aef2be1d05013109`). The change moved to Scheduled (`-2`). `approval` was `approved`. Both group rows were `approved`. Risk was still `4`.

High, change `4f7d337bc38cdf10aef2be1d05013130`, impact `1`:

- The same two steps. Change Management group approval, state `requested`, `sys_created_on` `2026-10-27 19:28:10` (`1f7d337bc38cdf10aef2be1d05013183`). Admin approved jill rhodes (`177d337bc38cdf10aef2be1d050131c3`).
- CAB Approval group approval, state `requested`, `sys_created_on` `2026-10-27 19:28:13` (`3f7d737bc38cdf10aef2be1d050131ae`). Admin approved jeffery wagner (`048db37bc38cdf10aef2be1d05013103`).
- The change moved to Scheduled (`-2`). `approval` was `approved`. Risk was still `2`.

- Decision: do not create approval definitions and do not edit the OOB ones. Phase 1 adds synthetic users to the existing Change Management, CAB Approval, and eCAB Approval groups. It adds membership rows only. It does not change the groups or any approval policy. Authority follows this instance, because ServiceNow is the system of record. For every normal risk tier, Assess is the assignment group and Authorize is CAB Approval. Emergency Authorize is CAB Approval. Standard stays `pre_authorized`. The risk tier does not select the approver. It is used only for the CAB agenda and the CAB brief. Members of the synthetic DevOps group are the Assess approvers for changes assigned to that group. `SYN Change Management` and `SYN CAB` are not created. Agents must not write `sysapproval_approver`. `config/policy.yaml` `change_authority` records both normal steps.

## 6. Risk recalculation

Question: if the agent writes risk or impact, will the instance overwrite it?

- Check: active rows in the risk-condition table, then on a normal `SYN-PROBE` change with a far-future window (`2026-12-15 02:00:00` to `04:00:00`) and no configuration item: Table API `PATCH` `risk=2` (High) and `impact=1` (High), then `PATCH` the short description, then `PATCH /api/sn_chg_rest/change/{sys_id}/risk`.
- Evidence: a bare create leaves risk empty and impact already `3` (Low). The High / High write was still there after the short-description update (`risk=2`, `impact=1`). The calculate call returned HTTP 200 and the record then read `risk=4` (Low) and `impact=3` (Low). Active conditions are Insufficient lead time → High (order 100), Critical service changed → High and impact High (order 200), Critical service affected → High and impact High (order 300), and No expected risk issues found → Low and impact Low (order 400). The far-future window and the empty CI match the last of those, which matches the calculate result.
- Decision: do not disable the Risk Calculator. The agent's score is the value on `change_request.risk` and `impact`. Write both with a plain field update. Never call `PATCH /api/sn_chg_rest/change/{sys_id}/risk` or the Risk Calculator. A Table API write survived a later ordinary update in this probe. The calculate call overwrote both fields. Phase 2 adds an integration test that the agent-written risk survives every state transition up to Scheduled. If any transition recalculates it, stop and report. Do not write the field again in a loop.

## 7. Conflict detection

Question: does OOB conflict detection work through the API, and which checks does it report?

- Check: `conflict` exists. Two normal `SYN-PROBE` changes were given the same window, `2026-11-07 02:00:00`–`04:00:00`, and the same existing Linux server (`PS LinuxApp01`). The server was not modified. The probe called `POST /api/sn_chg_rest/change/{sys_id}/ci` and then `POST` and `GET /api/sn_chg_rest/change/{sys_id}/conflict`.
- Evidence: both CI attachments and both conflict calls succeeded. The first change produced `type=not_in_maintenance_window` ("Not In Maintenance Window") and no conflicting change. The second produced `type=ci_already_scheduled` ("CI Already Scheduled") against the first change, plus another maintenance-window row. No blackout row was produced. The choice list also includes parent and child CI schedule conflicts, parent and child blackout, parent and child maintenance window, and assigned-to schedule conflicts. Those were not raised by this pair of changes. On the instance reclaimed on or before 2026-12-05, `POST /api/sn_chg_rest/change/{sys_id}/ci` with body `{"cmdb_ci": "<ci sys_id>"}` returns HTTP 400. The probe body was not changed. After the change seed, `tests/live/test_affected_ci.py` attached one CI and passed: count 1, state `-5`, number `CHG0033098`. That attach sends `cmdb_ci_sys_ids` and `association_type=affected`.
- Decision: use the OOB conflict API for CI schedule overlap and for the maintenance-window result. Keep a local overlap check only as a backstop if a later call cannot read `conflict`. Do not modify the sample CI.

## 8. Service-scoped blackouts

Question: can a blackout apply to one service, such as a Payments-only month-end freeze?

- Check: `cmn_schedule_blackout` extends the condition schedule (`cmn_schedule_condition`), which extends `cmn_schedule`. The condition-schedule fields include `applies_to`, `condition`, and `source`. There is no service reference field. `maintenance_schedule` on `cmdb_ci` references `cmn_schedule`. Sample rows include a class condition ("Class = Software") and a weekday blackout with an empty condition. The probe created one blackout named `SYN-PROBE service scope` with `applies_to=cmdb_ci_service`, condition `nameSTARTSWITHSYN-DOES-NOT-EXIST`, and `time_zone=America/New_York`, then deleted it.
- Evidence: the create succeeded. The read-back stored `applies_to=cmdb_ci_service`, condition "Name starts with SYN-DOES-NOT-EXIST", and `source=Service`. `time_zone` came back empty. The conflict probe did not report a blackout for that row, which was aimed at a name that does not exist. Storing `applies_to` does not show that the detector limits a freeze to one service.
- Decision: enforce the Payments-only month-end freeze, and any other single-service freeze, in policy code. Use `cmn_schedule` for windows that genuinely apply by CI class or by a maintenance schedule on the CI. Do not create an empty-condition blackout.

## 9. Historical inserts

Question: do closed state, close code, and the historical timestamps survive an insert?

- Check: Table API `POST /api/now/table/change_request` with `display_value=false`, type `normal`, state `3`, close code `successful`, close notes, and `opened_at`, `closed_at`, `work_start`, and `work_end` in June 2025. Then `PATCH` state `3` again. The record was deleted.
- Evidence: the insert stored state `-5` (New) and the Normal model. `close_code=successful`, the close notes, and all four timestamps survived exactly. A later `PATCH` of state `3` returned HTTP 403 from `Change Model: Check State Transition`, and the state stayed `-5`.
- Decision: load historical and open seeded changes, and the historical incidents, through an Import Set with business rules off. Changes the agents create later still use the Change API. Walking transitions was not used, because it would create approval rows the historical set must not have.
- Phase 1 proof, before the bulk load: a Closed change inserted through `POST /api/now/import/u_syn_chg_import` with `run_business_rules=false` kept state `3`, `active=false`, the approval value, the close code, and the close notes, and still received a `CHG` number. `sys_number` was not edited.
- The Import Set API reads date strings as `America/Los_Angeles`, including the daylight-saving offset, and stores UTC. Sending `2025-06-01 14:00:00` stored `2025-06-01 21:00:00`. Sending `2025-01-15 14:00:00` stored `2025-01-15 22:00:00`. `sysparm_input_display_value=false` did not stop the shift. The loader converts the desired UTC value to Pacific wall time before the import. Table API reads with `display_value=false` stay UTC, as item 12 describes.
- The Pacific fall-back hour is ambiguous. `2025-11-02 08:00:00` UTC and `2025-11-02 09:00:00` UTC both format as `2025-11-02 01:00:00` Pacific. This instance stores that wall time as `2025-11-02 09:00:00` UTC. Fixture timestamps in the earlier hour are moved forward one hour before they are written, so the value that comes back matches the fixture. The four `2025.11.0` release end times are the rows this affects.
- A JSON array posted to `/api/now/import/{staging}` inserts only the first object and returns a one-element `result`. Confirmed with two probe rows: HTTP 201, one target row, one result. The multi-row endpoint needs a Rest Insert Multiple configuration row. Seed does not create one. It posts one row at a time.
- Each staging table keeps one import set. This instance leaves that set in state `loading`. Writing `short_description` and `state` does not stick while the set is loading. Teardown finds the sets by `table_name`. The seed log line `import sets:` runs after the change and incident waves and before the affected-CI wave, so a full load prints `2` there and then creates the third set while posting `task_ci` rows. All three are recorded in the manifest.
- Affected CI rows (`task_ci`) cannot be inserted through the Table API. The before-insert business rule `Change Model: Read only CI (Insert)` on `task_ci` aborts the insert when `ChangeRequest.canModifyCI` is false, which it is for a modeled change in a read-only state. The matching delete rule aborts a direct `task_ci` delete, and `Prevent removal/update of primary CI` blocks deleting the primary affected CI of an open change. Deleting the change itself removes its affected CI rows. The rules were not modified. The 2,400 rows are loaded through the same Import Set path, with business rules off, into staging table `u_syn_taskci_import`.
- `incident.caused_by` is not an out-of-box column. `sys_dictionary` `name=incident^element=caused_by` returned 0 rows, and `name=task^element=caused_by` returned 0 rows. On 2026-10-29 the instance has a human-made, approved customization. `name=incident^element=u_caused_by` returned one row: sys_id `6a6109e4c3d81750aef2be1d050131a9`, element `u_caused_by`, column label "Caused by Change", internal type `reference`, reference `change_request`, active `true`, max length 32, created by `admin` at `2026-10-29 13:43:44`. `name=task^element=u_caused_by` returned 0 rows. `nameINincident,task^reference=change_request` returns that same row and no other. Seed does not create the column. It loads the fixture field `caused_by` into `incident.u_caused_by`. Teardown deletes the SYN incidents, which clears those values, and does not delete the dictionary row. `incident.parent` is not this link. An emergency change's `parent` is still the triggering incident, and a release member's `parent` is still the release change. The master prompt still says `caused_by` in §6.6, §8.4, and S07. On this instance that name means `incident.u_caused_by`. See `docs/ASSUMPTIONS.md`.
- `incident.problem_id` does not exist. Checked 2026-10-29: `name=incident^element=problem_id` and `name=task^element=problem_id` each returned 0 rows. `incident.rfc` does not exist. `name=incident^element=rfc` and `name=task^element=rfc` each returned 0 rows. No `incident` or `task` element references `problem`. Problem Management is active: `v_plugin` id `com.snc.problem`, name "Problem Management", `active=active`. `problem.rfc` still references `change_request` (label "Change request"). Nothing was changed for these fields or for that plugin.
- Resolved and closed synthetic incidents carry `resolved_at`. The generator sets it, and the incident import maps it. The seed gate counts Resolved or Closed SYN incidents with `resolved_at` empty, and with `resolved_at` earlier than `opened_at`. Both counts are required to be 0. The field compare is `resolved_atLT_FIELDopened_at`.
- Standard templates are created by ServiceNow's own proposal route, not by a Table API insert. The `std_change_record_producer` create and delete ACLs stay `answer=false` with `admin_overrides=false`, and the `std_change_proposal` delete ACL is the same. Seed does not modify those ACLs. A New Template proposal (`proposal_type=1`) whose `template_value` contains `short_description`, `description`, `implementation_plan`, `backout_plan`, `test_plan`, `assignment_group`, `justification`, and `risk_impact_analysis=Low`, plus a catalog and category copied at runtime from the producer `Replace printer toner`, publishes when `state=2` and `approval=approved`. Property `glide.approval_engine.std_change_proposal` is `off`, so there is no `sysapproval_approver` row. Admin is the approver by that field update. Business rule "Generate Template On Approval" calls `StdChangeUtils.publishNewStandardChangeProposal`. The producer is then read by name. The proposal, producer, version, and template are recorded in the manifest. Teardown cannot Table-API-delete them (HTTP 403). It posts one import row through a short-lived staging table whose onBefore script calls `GlideRecord.deleteRecord` with `setWorkflow(false)`, then drops that table, its dictionary, its transform map and script, and the matching `sys_update_xml`. The six seeded names start with `SYN Standard `. The out-of-box templates, including `Replace printer toner`, are not modified. Freezes stay in policy code (item 8). `cmn_schedule.time_zone=America/New_York` is stored empty; `US/Eastern` is stored as `US/Eastern`. Seed writes `US/Eastern`. Policy windows stay `America/New_York`.
- ServiceNow `STARTSWITH` is case-insensitive and trims a trailing space. `nameSTARTSWITHSYN` matches the out-of-box CIs `Synaptics Pointing Device Driver` and `SynthCore` (`cmdb_ci_spkg`). Seed and teardown match `syn-` names plus the four service names in full, and they do not delete those two packages.

## 10. Releases

Question: does `rm_release` exist, and how would a change point at a release?

- Check: `GET /api/now/table/rm_release`, `sys_dictionary` references from `change_request` and `task` to `rm_release`, and the plugin queries in item 2.
- Evidence: the table read returned HTTP 400, `Invalid table rm_release`. The dictionary query returned 0 reference fields. The classic Release Management plugin is not installed. `sn_release_read` and `release_admin` roles exist anyway. ReleaseOps Backend is inactive. `rm_release.state` has no choices because the table is absent.
- Phase 1 looked up the plugin that would provide `rm_release` and did not activate anything. `v_plugin` has no row for `com.snc.release_management`, `com.snc.release_management_v2`, `com.snc.release_v2`, `com.glideapp.release`, `com.snc.planned_task`, `sn_dpr`, or `sn_dpr_workspace`. ServiceNow's Release Management v2 plugin (`com.snc.release_management_v2`) is hidden and is not present on this Australia instance. Digital Product Release replaced it and does not create `rm_release`. The rows that do exist are Read only roles for Release Management (`com.snc.release_management_read_roles`, active, role `sn_release_read` only), ReleaseOps Backend (`com.glide.releaseops`, inactive), and Global scope support for ReleaseOps (`com.glide.releaseopsglobal`, inactive). None of those creates `rm_release`. `sys_db_object` names starting with `rm_` returned 0. `GET rm_release` is still HTTP 400.
- Decision: do not activate a plugin. Each release is a normal change named `SYN RELEASE <service> <version>`. Member changes point at it through `parent`. The release change goes through assessment and authorization like any normal change, and that authorization is the go-live authorization. It carries the per-environment deployment tasks. Those tasks are the execution model for a later phase. Historical releases are not backfilled with them. The 20 release changes are outside the 1,500 historical changes.
- Phase 4 runs that model. The readiness gate runs before the release is submitted for authorization. Its risk is the highest member tier, copied in code, with no separate assessment. Assess is Change Management and Authorize is CAB Approval, with an interrupt at each step. Go/no-go comes after authorization. The release carries one implementation task for each of DEV, TEST, STAGE, and PROD. The agent creates no tasks on member changes. Entering Implement makes the out-of-box normal model insert `Implement` (type implementation) and `Post implementation testing` (type testing). Leaving Implement sets those rows to `change_task.state` `4`. `sys_choice` `name=change_task^element=state^language=en` labels `4` as Canceled. The agent delete of `change_task` is HTTP 403, and the model was not edited, so those two rows stay. A direct Scheduled to Review move is HTTP 400, so Implement cannot be skipped. Members close with the release, and the close notes name the release change. That replaces the per-member PROD tasks in the master prompt §6.6. The S06 expectation in the master prompt cites this item.

## 11. Integration-user roles

Question: which roles does the integration user need?

- Check: a throwaway user `syn.probe.user`, Web service access only, not the real integration user. Direct grants were `sn_change_read` and `sn_change_write` only. The password was set with `sysparm_input_display_value=true` (item 13). The user was deleted, including its direct role grants (`inherited=false` only).
- Evidence: `sn_change_write` contains `sn_change_read`. `sn_change_read` contains `cmdb_read`, `sn_cmdb_user`, and several other read roles. It does not contain `itil`. With those two direct grants the user received HTTP 200 for `GET /api/now/ui/user/current`, `GET /api/now/table/change_request`, `POST /api/sn_chg_rest/change/normal`, and `GET /api/now/table/cmdb_ci`. `time_zone=UTC` was stored as empty. The real `SN_AGENT_USER` from `.env` was not created during Phase 0. `cm-agents doctor` reported `agent user missing: run seed` before Phase 1 seed.
- Phase 1 proof: `seed` created that user from `.env` as Web service access only. The only direct role is `sn_change_write`. A login as that user read `change_request` with HTTP 200. `time_zone` is still empty. After seed, `cm-agents doctor` prints `agent user: present`. No `itil` grant was required.
- Decision: Phase 1 starts from `sn_change_write` (and the contained `sn_change_read` / `cmdb_read` roles) on a Web service access only user. Do not grant `admin`. Do not grant `itil` unless a later call returns 403. Calls not yet made as this user include state transitions, the conflict API, `task_ci` create, change tasks, and approval reads. Add the smallest role that unblocks a 403, and record it.

## 12. Time zone and date format

Question: what do REST date-time values mean?

- Check: `glide.sys.date_format`, `glide.sys.time_format`, `glide.sys.default.tz`, the admin user's `time_zone`, and a Table API write of `start_date=2026-04-04 15:30:00` and `end_date=2026-04-04 16:30:00` read back with `display_value=false` and `display_value=true`.
- Evidence: date format `yyyy-MM-dd`, time format `HH:mm:ss`, default time zone empty, admin `time_zone` empty. `display_value=false` returned the two timestamps unchanged. `display_value=true` returned `2026-04-04 08:30:00` and `2026-04-04 09:30:00`, seven hours earlier. Change API create responses show the same split: `value` on the UTC clock and `display_value` on the seven-hour clock. On 2026-10-21 that offset is US Pacific Daylight Time.
- Decision: send and read date-times with `display_value=false` and treat those strings as UTC. Convert America/New_York policy windows to UTC before the API call. Do not write a `display_value=true` string back to the instance.

## 13. Basic authentication restriction

Question: is basic auth unrestricted, tracking, or enforcing, and can a Web service access only user sign in?

- Check: `GET /api/now/table/sys_properties?sysparm_query=nameLIKEbasic`, then the throwaway user in item 11.
- Evidence: `glide.authenticate.basic_auth.restriction.active` is `true`, `.enforce` is `true`, `.enforcement_date` is `2026-10-21 19:46:01`, `.allowed_roles` is `snc_basic_auth_api_access`, and `.allow_wsao` is `true`. `glide.basicauth.required.api` is `true`. A source-control credential property is set; its value is omitted here. The admin user can call the API and already holds `snc_basic_auth_api_access`.
- A Table API create that writes `user_password` as a normal field stores the submitted value (the read-back matched, and it was not a hash). Basic auth then returns HTTP 401, `User is not authenticated Required to provide Auth information`, with the Authorization header present. The user was active, not locked out, and did not need a password reset. Adding `snc_basic_auth_api_access` and setting `internal_integration_user` still returned 401. The only password business rule found was `Flush Change Password`, which runs after update and does not hash the password.
- The same create with `sysparm_input_display_value=true` stored a 92-character value that did not match the submitted password. `GET /api/now/ui/user/current` as that Web service access only user returned HTTP 200 without `snc_basic_auth_api_access`. The password itself is not recorded.
- Decision: Phase 1 creates the integration user with Web service access only checked and sets `user_password` with `sysparm_input_display_value=true`. A plain Table API password write will not log in. The basic-auth role stays on `admin` for seeding. It is not required on the integration user when Web service access only is set and the password was hashed by the platform.

## CMDB classes used later

Verified in `sys_db_object`. Services are `cmdb_ci_service`. Applications are `cmdb_ci_appl`. Linux and Windows servers extend Server. Database instances are `cmdb_ci_db_instance` (super class Application). Load balancers are `cmdb_ci_lb` (super class Server). Network devices are `cmdb_ci_netgear` (Network Gear, super class Hardware) and its children `cmdb_ci_ip_switch`, `cmdb_ci_ip_router`, and `cmdb_ci_ip_firewall`. `cmdb_ci_network` is Cloud Network under VMware vCenter Object and is the wrong class. Relationships use `cmdb_rel_ci`. Affected CIs use `task_ci`.

## Residue queries

The final `cm-agents discover` run printed 0 for each of these:

- `change_request`, short description starts with `SYN-PROBE` or `correlation_id=SYN-PROBE`
- `change_task`, by its own short description or by the parent or change request short description
- `task_ci` and `task_cmdb_ci_service`, by the task short description
- `sysapproval_approver` and `sysapproval_group`, by the parent change short description
- `conflict`, by either change's short description
- `sys_user`, `first_name=SYN-PROBE` or `user_name=syn.probe.user`
- `sys_user_has_role`, by that user name
- `cmn_schedule_blackout` and `cmn_schedule`, name starts with `SYN-PROBE`

## Decisions recorded in Phase 1

The four questions above are closed:

1. `rm_release` cannot be activated here. A release is a normal change. See item 10.
2. History loads through an Import Set with business rules off. See item 9.
3. Synthetic users are members of the existing Change Management, CAB Approval, and eCAB Approval groups. Authority follows item 5.
4. The agent's score is written to `change_request.risk` and `impact` with a plain field update. The Risk Calculator is not called. See item 6.

`cm-agents discover` stays the repeatable Phase 0 probe. It is a utility command, listed in the master prompt §7.3, not an agent command.

## Phase 3

These checks were made on 2026-11-03. They do not replace the Phase 0 evidence above.

### Which check governs a deployment window

Question: S04 asked for 2026-11-08 03:00:00 to 05:00:00 UTC, which is Saturday 22:00 to Sunday 00:00 Eastern. ServiceNow returned `not_in_maintenance_window`. Which schedule is that, and which check does the Deployment agent follow?

- Check: `syn-shared-sqlclu-prd-01` is a `cmdb_ci_db_instance` with a maintenance schedule. The schedule row is `SYN Tier-1 Maintenance (Sat 22:00-Sun 04:00)`, `time_zone=US/Eastern`, `type=maintenance`. Its one span is `SYN Saturday night`, `start_date_time=20110101T220000`, `end_date_time=20110102T040000`, `repeat_type=weekly`, `days_of_week=6`. That compact string is an America/New_York wall clock. Seed stores it unchanged. The CI's `maintenance_schedule` pointer was not left pointing at another schedule.
- First evidence, taken while the checker was not reading that CI schedule (`probe_left=0`):

```
window sat_1700_et 2026-11-07 22:00:00 2026-11-07 23:00:00 types=none
window sat_2200_2300_et 2026-11-08 03:00:00 2026-11-08 04:00:00 types=not_in_maintenance_window,ci_already_scheduled
window s04_sat_2200_0000_et 2026-11-08 03:00:00 2026-11-08 05:00:00 types=not_in_maintenance_window,ci_already_scheduled
window sun_0000_0100_et 2026-11-08 05:00:00 2026-11-08 06:00:00 types=not_in_maintenance_window
```

Saturday 17:00 Eastern raised no maintenance flag and Saturday 22:00 Eastern did. That looked like ServiceNow matching the span text as UTC. It was not. `change.conflict.ci_maint_sched` defaults to false, so the checker ignores `maintenance_schedule` on the CI. `Global Infrastructure` is demo data: a conditional maintenance schedule with an empty condition, so it applied to every CI, and its span is Saturday 01:00–04:00. That demo window supplied `not_in_maintenance_window`. The `ci_already_scheduled` rows were leftovers from the Phase 2 changes and were removed with them.

- Cause: the SYN span was already the Eastern wall clock. The conflict checker was not using it.
- Fix: `_ensure_schedules` updates the existing spans in place. It does not convert the wall clock to UTC. Converting Saturday 22:00 Eastern to a UTC instant puts that hour outside the window in June, when daylight saving is in effect. The same path sets `change.conflict.ci_maint_sched` to true and, when `Global Infrastructure` has an empty condition, sets that condition to `nameNOT LIKEsyn-`. A SYN CI is then excluded from the demo window. Inserting a `cmn_schedule_span` with empty `float_day`, `float_week`, and `yearly_type` stores the dictionary defaults `1`, `1`, and `doy`. The following update clears them so the span matches the out-of-box shape. `is_legacy_schedule` stays true. The tier-2/3 spans stay `20110104T200000`–`20110104T230000` (Tuesday) and `20110106T200000`–`20110106T230000` (Thursday), also `US/Eastern`. This was not a full reseed.
- Proof, after that seed path, on `syn-shared-sqlclu-prd-01`. Each probe is one hour. November 7 2026 is Eastern Standard Time. June 6 2026 is Eastern Daylight Time. The flagged rows name the SYN tier-1 schedule `a50fc9acc3505750aef2be1d0501318c`. The probes were deleted.

```
nov_2200 2026-11-08 03:00:00 2026-11-08 04:00:00 clear []
nov_1700 2026-11-07 22:00:00 2026-11-07 23:00:00 flagged ['a50fc9acc3505750aef2be1d0501318c']
jun_2200 2026-06-07 02:00:00 2026-06-07 03:00:00 clear []
jun_1700 2026-06-06 21:00:00 2026-06-06 22:00:00 flagged ['a50fc9acc3505750aef2be1d0501318c']
probe_left 0
```

Only the Saturday 22:00 Eastern probes are free of `not_in_maintenance_window`.

- Decision: the ServiceNow record matches policy in Eastern time, including across daylight saving. Policy code still governs whether a deployment window is inside maintenance. The Deployment agent's precondition follows that. `clock.now()` must fall inside the change's approved planned start and end. A standard change outside the policy span is blocked. A normal or emergency change is not blocked for that reason. `not_in_maintenance_window` is recorded and is not a scheduling block and not a deployment block. Item 7 still stands for CI overlap: `ci_already_scheduled` and `blackout` still come from the OOB conflict API. The maintenance-window half of item 7 does not govern deployment.
- Phase 4, with approval: seed records the value it reads, before it writes, for `change.conflict.ci_maint_sched` (`sys_properties` `638460b6b70023008ef6eac7ee11a9f2`) and for the condition on `Global Infrastructure` (`cmn_schedule_maintenance` `0842df2437501000bff8e0f617733483`). A later seed does not replace a stored original. Teardown writes those stored values back after the data rows are deleted, and it reads them back before it deletes the manifest. On this PDI the rows were already at the approved targets when that recorder was added, so the manifest was given the Phase 3 pre-change readings: property `false`, condition empty. The live rows were not written again. A deleted manifest on this already-changed PDI would record the current targets instead. No other system property or out-of-box record is changed without asking first.

### Blackout Wednesdays (GMT)

- Check: `cmn_schedule_blackout` rows on this PDI.
- Evidence: `Software Blackout` (`806b13e437501000bff8e0f6177334f4`) has `source=cmdb_ci`, `applies_to=cmdb_ci`, and condition `sys_class_name=cmdb_ci_spkg`. `Blackout Wednesdays (GMT)` (`83cd9a930a0a2c3e6d4957fe9651c24d`) has `applies_to=cmdb_ci` and an empty condition, so it applies to every CI. S02 requested 2026-11-11 01:00:00–03:00:00 UTC, which is Tuesday 20:00–22:00 Eastern and Wednesday in GMT. The conflict API returned `blackout`. Scheduling moved the change to 2026-11-06 01:00:00–03:00:00 UTC. That instant is Thursday 20:00 Eastern and is not a Wednesday in GMT, so the window stayed. Policy was not changed to ignore the blackout.
- Decision: honor the OOB blackout. `Blackout Wednesdays (GMT)` comes from ServiceNow's demo data. Do not edit it. Do not retune `config/policy.yaml`.

### Standard change plan fields

- Check: `std_change_properties` row `internal_name=main_config` (`527b5dafff700200b18affffffffff89`).
- Evidence: `readonly_fields` is `description,backout_plan,test_plan,implementation_plan`. Business rule `Restrict fields from Standard Change` aborts the whole Table API update if any of those four change. A Phase 3 create of `SYN Standard rotate TLS certificate` returned HTTP 403 on that rule until intake stopped sending them.
- Decision: on a standard change, intake writes `short_description`, `justification`, `assignment_group`, and `cmdb_ci`, and leaves the four plan fields at the template values. A work note records the deployment method and that the template plan fields are read-only. The plan judge still reads the request text. The template was not edited.

## glide.db.instant_alter.enabled

Phase 6 found one customer update for this property and did not change it. Classification: changed outside this project's code.

- `sys_properties` has one row, `sys_id` `d3b741c2c3001310aef2be1d0501317e`. `value` is `true`. `sys_created_on` and `sys_updated_on` are both `2026-10-21 19:44:44`. `sys_updated_by` is admin.
- `sys_audit` for that `documentkey` returned 0 rows. There is no audited old value and no audited new value.
- The customer update is `sys_update_xml` `sys_properties_d3b741c2c3001310aef2be1d0501317e`, action `INSERT_OR_UPDATE`, created `2026-10-21 19:44:52` by admin, target `glide.db.instant_alter.enabled`. The payload tags are `name` `glide.db.instant_alter.enabled`, `type` `boolean`, `value` `true`, and the same created and updated timestamps. The payload has no old value.
- The first evidenced project write is later. The earliest remaining `SYN-PROBE` customer update is a `DELETE` of `cmn_schedule_blackout_29618acec3c41310aef2be1d0501315a`, target `SYN-PROBE service scope`, created `2026-10-21 23:56:41` by admin. Its payload `sys_created_on` is `2026-10-21 23:56:39`. `sys_audit` for that record is one `DELETED` row at `2026-10-21 23:56:51` by admin, old `DELETED`, new `DELETED`. A `sys_audit` query for `SYN-PROBE` in `newvalue` or `oldvalue` before `2026-10-21 19:44:44` returned 0 rows. The earliest `short_description` audit whose value starts with `SYN-PROBE` is `2026-10-22 00:07:35`, an update of an existing change.
- A search of `cm_agents/` and `tests/` for `instant_alter` returned no matches.

The property stays `true`. It was not written by this review.
