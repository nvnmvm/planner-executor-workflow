# Web plan handoff

Follow the [approval rules](../SKILL.md#plan-and-approval). Approval covers only the named revision and actions. “Execute here” does not by itself authorize posting a task sheet. “Upload the plan” alone does not authorize implementation. If both were approved together, record that once; do not ask again. Never infer release or deployment permission.

The planner must not claim it inspected local files unless it had access to the
same repository revision. Use `unknown` for unverified repository facts, models,
costs, and permissions.

```text
Planning mode: <LIGHT/L1, STANDARD/L2, DEEP/L3; DIRECT only for authorized trivial work without a plan>
Goal: <observable outcome>
Identity: <project / task / plan revision; reuse existing IDs; mark replaced revisions as superseded>
Baseline: <existing source + revision/hash or new build + target; if unknown, only approved fact-finding>
Decisions and constraints: <only decisions that must be preserved>
Approval: <evidence/date and scope by action: execute, post to named destination, release, deploy; unspecified = not authorized>
Resume if applicable: <match IDs and baseline to progress/result and acceptance first; do not replay accepted work; resolve active ownership before continuing only approved unfinished steps>

Role recommendations (separate from authorization; GPT Planner Sol Medium/High, Gemini Neon Medium/High; Reviewer Sol High/Neon High; ordinary Executor Terra Low/Medium or Hydrogen Medium; web research Luna Medium/Helium Medium; local lookup Luna Medium/Hydrogen Low; stronger core execution only with justified risk; planning/review above High and Astra only by explicit user request):
- Planner: <GPT model/effort/fit/cost/host/availability; Gemini model/effort/fit/cost/host/availability; preferred>
- Executor: <GPT and Gemini, same fields; preferred; approved PINNED or CAPABILITY route>
- Explorer/Subagent: <GPT and Gemini for each enabled role/subtask; N/A if disabled>
- Reviewer: <GPT and Gemini, same fields; preferred; project-required acceptance owner>
- Host combinations: <GPT→GPT; Gemini→GPT; GPT→Gemini; Gemini→Gemini; identify feasible/unsupported, preferred and required handoff; no implied dispatch>
- Model source/date: <current official host catalogs; known availability or PENDING_PREFLIGHT; actual model or UNKNOWN>
- Subagent mode / authorized fallback: <DISABLED or ENABLED; if enabled, specify integration owner and concurrency cap; no implied fallback>

Tasks:
- ID: T1
  Objective: <one bounded outcome>
  Difficulty and reason: <level and brief rationale>
  Model routing: <PINNED exact model, or CAPABILITY requirements; actual model or UNKNOWN>
  Recommendation profile: <INHERIT Executor (both GPT and Gemini, effort, fit, cost, host/tools, availability and preference); or explicit named dual-profile override with rationale>
  Preferred model: <inherit the owner profile; state a different recommendation only with a reason; does not authorize invocation>
  Optional fallback: <model and switching condition; omit if unnecessary>
  Cost: <estimate or unknown>
  Tool/host: <native agent, CLI, connector, or UI tool>
  Owner and scope: <one owner; read/write paths; shared writes serialized by the integration owner>
  Depends on: <prior outcome IDs or none; pause dependent work on failure>
  Steps: <stable step ID | concrete action | expected observation>
  Execution record: <same step ID | actual result | evidence or unrun reason | next step if needed>
  Acceptance: <observable conditions>
  Validation: <discovered commands and expected evidence>

Final review: <GPT and Gemini recommendations; actual authorized reviewer and evidence; preserve required GPT acceptance or mark pending>
External actions: <destination and authorization reference, or NONE>
Optional evidence (omit inapplicable lines):
- Preflight: <decision-changing unknowns, bounded read-only checks and stopping condition; verified source revision/hash or new-build target>
- Exceptions: <trigger | authorized recovery/retry limit | stop condition | decision requiring approval; continue independent work>
- Execution choice: <existing tool, deterministic program, model or UI; compare one owner with program concurrency against added workers, service limits and coordination cost>
- Shared contracts: <interfaces and state semantics, dependency IDs, file owners and serial integration owner>
- Batch manifest: <one owner maintains stable item ID, source reference, expected count, destination/name, writer, status and exception; set one aggregate request concurrency limit across all workers; distinguish empty, absent, inaccessible and out-of-scope items>
- Incremental processing: <representative first item from acquisition through output opening and comparison; process independent items as discovered, retry failed items only, preserve verified outputs and check name collisions using distinguishable source names and never overwrite unrelated files>
- Resource lifecycle: <temporary paths, owner, purpose, reuse/recovery needs, cleanup authorization and review time; after acceptance and confirmed writer stop, remove only authorized, identified disposable task files. Preserve originals, deliverables, shared dependencies and files of unknown ownership; check reusable tools for credentials or private data before reuse. Verify retained files and deliverable checksums after cleanup and report skipped cleanup with reasons>
- Verification matrix: <target versions and real environments versus substitutes; normal and failure paths, disable/re-enable with external state changes during disablement, upgrade/uninstall, retained state, rollback, concurrency and long-running processes where relevant. Simulated evidence cannot replace required real-host tests>
- Batch verification: <reconcile every expected item, order, size and fidelity as relevant; inspect rendered output and source quality separately. For lossless images compare embedded color and transparency. Report missing items and source anomalies without silently changing them>
- Counts: <derive integer passed/eligible totals from status records; state treatment of N/A, pending and PARTIAL>
- Delegation: <shared baseline, approved limit, first sample for CLI batches, deadline; after timeout confirm the prior writer stopped and inspect the diff before any authorized reassignment>
- Integration: <merged revision, cross-block tests, regressions and unresolved checks; independent reviewer accepts once on the integrated evidence>
- Delivery: <predefine distinct minimum candidate and formal acceptance criteria, approved destination, checksum verification and rollback instructions. Record artifact/version, tested environment, real vs simulated and skipped checks. Record candidate delivery, acceptance, release and deployment authorization separately. PARTIAL does not pass acceptance>
```

Example subtask table for any host:

| Subtask | Difficulty and reason | GPT (effort; fit/cost) | Gemini (effort; fit/cost) | Preferred route / host / availability | Depends on | Validation |
| --- | --- | --- | --- | --- | --- | --- |
| T1: inspect parser callers | Level 2: several files | GPT-6 Luna Medium; bounded discovery; lower | Gemini 4 Hydrogen Low; bounded discovery; lower | CAPABILITY: repository inspection; Luna preferred in Codex, native workspace; both availability PENDING_PREFLIGHT, actual UNKNOWN | None | Parser tests and diff review |

Keep the plan proportionate. LIGHT may combine matching role recommendations and use a single outcome; STANDARD lists independent outcomes and dependencies; DEEP retains risk gates, rollback and verification details. Define both model families once per owner, reference the full profile explicitly and list only justified exceptions. If one outcome equals one step, combine their presentation; in project TASKs preserve required Step ID, Action, Expected Result, Files/Scope and Verification columns and map outcome-level metadata to those IDs. Never drop required fields or acceptance checks, or change an approved route. Separate tasks only when ownership or dependencies justify it. Verify requested models are callable with required tools and permissions; a
model catalog alone is not proof. In CAPABILITY mode, use the current host/model
when it meets the need. Use only authorized fallbacks, preserve the current
primary model, and do not recursively delegate.
For UI work, name the app, required result, and available UI permissions.

## Worked example: One optional exporter behavior

T1 delivers one outcome: the exporter can skip blank lines when requested and preserves existing output by default. One owner handles the whole change. Illustrative recommendations: GPT-6 Luna Medium or Gemini 4 Hydrogen Medium for a bounded change; prefer Luna on Codex or Hydrogen on Antigravity after verifying native access, both lower relative cost, availability unverified. Planner and Reviewer also require dual recommendations in a full plan; this abbreviated example shows the execution steps.

| Step | Action | Expected observation |
| --- | --- | --- |
| T1.1 | Locate the export entry point, option handling and existing fixtures. Capture default output for a mixed input. | The plan now has verified paths and a baseline to compare against. |
| T1.2 | Add the opt-in filter at the identified boundary. | With the option enabled, whitespace-only lines disappear and nonblank entries retain their formatting. |
| T1.3 | Compare default output with the baseline, then check enabled output on the same fixture. | Both checks have recorded results, with any skipped check identified. |

Final review: GPT-6.2 Sol High or Gemini 4 Neon High (availability unverified; higher relative cost) for checking approved behavior and regression evidence. Preserve the authorized GPT acceptance owner where required.

## Worked example: Reject a mismatched task result

One owner delivers a single outcome: the workspace checker reports a RESULT
whose task ID differs from its TASK. Model selection applies to this whole
subtask. The following observations are expectations for the plan.

| Step | Action | Expected observation |
| --- | --- | --- |
| T1.1 | In a disposable project copy, change only the current RESULT ID. Run the existing checker against the copy. | The old checker passes, reproducing the missed mismatch. If it already rejects the input, record that and reassess. |
| T1.2 | Compare the IDs from the dedicated task headings. Exercise the changed check with the same copy. | A failing check identifies the conflicting record. |
| T1.3 | Check a matching pair, an idle project, a task awaiting a RESULT and a record mentioning an old ID in prose. | Each valid case passes. |
| T1.4 | Record the commands, observed outcomes and revision for T1.1–T1.3. | The next host can locate the tested change and distinguish verified cases from any still open. |
