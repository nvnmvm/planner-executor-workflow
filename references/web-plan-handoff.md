# Web plan handoff

Follow the [approval rules](../SKILL.md#plan-and-approval). For a GitHub handoff, confirmation to execute the presented plan authorizes posting its task sheet and executing its listed steps. Include the confirmation and its scope so the receiver can proceed directly.

The planner must not claim it inspected local files unless it had access to the
same repository revision. Use `unknown` for unverified repository facts, models,
costs, and permissions.

```text
Planning mode: <LIGHT/L1, STANDARD/L2, DEEP/L3; DIRECT only for authorized trivial work without a plan>
Goal: <observable outcome>
Repository/revision: <path and commit or unverified>
Decisions and constraints: <only decisions that must be preserved>
Approval state: <proposal, or user explicitly authorized execution>

Role recommendations (separate from authorization; GPT Planner Sol Medium/High, Gemini Neon Medium/High; Reviewer Sol High/Neon High; ordinary Executor Terra Low/Medium or Hydrogen Medium; bounded lookup Luna Medium/Hydrogen Low; stronger core execution only with justified risk; planning/review above High and Astra only by explicit user request):
- Planner: <GPT model/effort/fit/cost/host/availability; Gemini model/effort/fit/cost/host/availability; preferred>
- Executor: <GPT and Gemini, same fields; preferred; approved PINNED or CAPABILITY route>
- Explorer/Subagent: <GPT and Gemini for each enabled role/subtask; N/A if disabled>
- Reviewer: <GPT and Gemini, same fields; preferred; project-required acceptance owner>
- Host combinations: <GPT→GPT; Gemini→GPT; GPT→Gemini; Gemini→Gemini; identify feasible/unsupported, preferred and required handoff; no implied dispatch>
- Model source/date: <current official host catalogs; known availability or PENDING_PREFLIGHT; actual model or UNKNOWN>
- Subagent mode / authorized fallback: <explicit decision; fallback only if approved>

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
  Files/ownership: <relevant paths; sole writer for shared files>
  Depends on: <IDs or none>
  Steps: <stable step ID | concrete action | expected observation>
  Execution record: <same step ID | actual result | evidence or unrun reason | next step if needed>
  Acceptance: <observable conditions>
  Validation: <discovered commands and expected evidence>

Final review: <GPT and Gemini recommendations; actual authorized reviewer and evidence; preserve required GPT acceptance or mark pending>
External actions: <publishing or other externally visible changes>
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

Final review: GPT-6.2 Sol Medium or Gemini 4 Neon Medium (availability unverified; medium relative cost) for checking approved behavior and regression evidence. Preserve the authorized GPT acceptance owner where required.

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
