---
name: planner-executor-workflow
description: Plan, execute, and verify coding tasks across Codex, Antigravity, DeepSeek Harness, or OpenClaw. Present multi-step plans for confirmation before implementation or publishing; use a supplied approved READY plan directly.
---

# Planner–Executor Workflow

Follow the active host’s rules, the nearest applicable `AGENTS.md` and the approved project task. Preserve scope, unrelated data, secrets and Git internals. Helpers must not delegate or invoke another AI helper.

## Plan and approval

### Proportional planning

Classify by actual risk, scope and dependencies before writing a plan. Use the smallest sufficient mode; increase it if new evidence reveals material risk. DIRECT (L0): explicitly authorized trivial operation, one agent, targeted check, no formal plan or recommendation table needed. LIGHT (L1): bounded single-file fix; compact goal, baseline/scope, steps, dual GPT/Gemini recommendations (combine roles only when they share recommendations; preserve actual ownership), preferred route, risk and acceptance. STANDARD (L2): multi-file/integration work; role recommendations, dependent outcomes, file ownership, stable steps, validation, and applicable handoff alternatives. DEEP (L3): architecture/security/permission/migration/concurrency; retain full technical decisions, risk gates, failure recovery/rollback, verification matrix and independent acceptance. A higher-risk finding escalates the affected plan; stop and seek required approval for a changed scope or route. Do not treat planning level as permission. Formal project TASKs retain all fields required by the project regardless of mode; no approval, safety, baseline, ownership or acceptance requirement may be compressed away. Existing approved READY plans are not automatically revised.

Handle explicitly requested Level 0 edits and bounded Level 1 fixes directly with one agent. Reuse verified paths and checks when current, and inspect only gaps. Escalate when the change crosses module boundaries or introduces material risk. For multi-step work, delegation or cross-host execution, present the plan in chat and wait for explicit approval before implementation or publication. Editing the draft, selecting a model or marking a task READY does not authorize execution. Carry the approved revision, scope and confirmation into the handoff. The recipient proceeds after checking live prerequisites. If evidence conflicts with the plan, pause the affected step and report the smallest adjustment.

**Conditional planning gates.**

For L2–L3 or uncertain routes, identify facts that could change the plan. Check only those facts read-only within existing authorization, with a bounded scope and stopping condition. Verify source entry points and revision/hash for an iteration, or target version and requirements for a new build. Stop when evidence is sufficient. Skip discovery when current evidence already answers the questions. Report inaccessible facts and pause only dependent work.

Keep one effective approved revision and baseline. When the user approves a scope or route change, mark conflicting decisions superseded and retain their history and approval evidence. State foreseeable exception triggers, permitted retries or recovery, and stop conditions. Group decisions needing new authorization; continue independent authorized work while a decision is pending. High-risk or external actions retain their own authorization gates.

Choose execution methods before assigning workers. Prefer suitable existing tools, then deterministic batch processing where useful, and use model judgment or UI interaction where required. Combine them when appropriate. Compare one owner with program concurrency against additional workers, accounting for shared service limits, context transfer, waiting, integration, retries and review. Parallelize only independently acceptable outcomes with sufficient expected benefit. Record the reason when routing is consequential.

For parallel work, establish shared interfaces, state semantics and dependencies first. Assign one writer per file and an integration owner for shared changes. Coordinate contract changes before dependent work proceeds. Use only supported, approved routes and fallbacks. Do not switch to sequential execution unless that fallback is approved. After timeout or interruption, confirm the previous writer stopped and inspect its diff before explicitly transferring ownership. If stopping cannot be confirmed, leave shared writes blocked. Integrate and rerun cross-block checks on one revision. A failed merged regression blocks acceptance until repaired and rechecked. Then obtain the designated independent review. Compare efficiency only at the same scope and verification quality, including retries and review. Report observed costs and timing only, with UNKNOWN for unavailable metrics.

Apply the relevant [handoff evidence fields](references/web-plan-handoff.md) to local plans as well. Record temporary resource ownership and retention when needed. Clean up only identified disposable task files after acceptance and confirmed writer termination, with authorization. Preserve originals, deliverables, shared resources and files of unknown ownership.

State the goal, affected files, constraints, risks and intended external actions. Use one row and one owner per independently acceptable outcome. Keep its discovery, implementation and validation together. Prefer a single outcome/step table when they map one-to-one; otherwise map each outcome to stable Step IDs and put shared information in one place. Preserve action, expected observation, scope, verification and dependency information. Use references to common fields rather than duplicating them. Use the [handoff template](references/web-plan-handoff.md).

| Role / task / owner | Difficulty and reason | GPT recommendation (model / effort / reason / cost / availability) | Gemini recommendation (model / effort / reason / cost / availability) | Preferred route / tool / host | Dependencies | Acceptance and validation |
| --- | --- | --- | --- | --- | --- | --- |

Give each step an ID, action and expected observation. Use bounded discovery for unknown files or test commands. Every plan that is presented (including a cross-host handoff) must recommend both GPT and Gemini separately for the Planner, Executor, Reviewer, and each applicable Explorer/Subagent role, and for every actual subtask. Define a default dual-provider recommendation profile for each actual role/owner; every actual subtask may explicitly INHERIT the full Executor profile (both families, effort, reason, relative cost, host/tools and availability), or name a complete exception with a task-specific reason. Inherited fields must resolve unambiguously; no empty/implicit route. Do not create hypothetical workers or alternate model calls for sequential steps. For each family specify a concrete current model name/ID and supported reasoning effort (or explicitly UNKNOWN if not verifiable), fit/reason, relative resource cost or UNKNOWN, host/tool requirements, and availability evidence/date or PENDING_PREFLIGHT. State one preferred model/role combination for this task and why; show viable GPT→GPT, Gemini→GPT, GPT→Gemini and Gemini→Gemini handoff alternatives where applicable (one compact line for LIGHT, concise feasibility for STANDARD, detailed only for consequential DEEP alternatives), marking unsupported combinations rather than promising dispatch. For disabled roles say N/A; do not create agents merely to fill the table. Simple direct edits stay lightweight.

**GPT model preference:** GPT planning defaults to the current verified Sol model (GPT-6.2 Sol at the 2026-12-07 baseline), including Level 3 plans. Adjust supported reasoning effort to the risk, with High as the default planning ceiling and Extra High only on explicit approval, not automatic escalation. For new plans, recommend or invoke Astra for any role only when the user explicitly requests Astra for that task/role; complexity, available quota, an absent Sol model, or a generic approval is not sufficient. Do not silently switch the active session model. Use the routing table below for review, execution and subagents. Keep the separate Gemini recommendations. Previously approved READY routes are not retroactively rewritten; if a new instruction conflicts with a specific approved route, pause the affected work and obtain a Planner-approved revision.

### Cost-aware default routing (user preference, 2026-12-07)

Choose the lowest reasonable cost and supported reasoning effort that can meet the actual outcome and validation requirements. These are recommendation defaults, not measured cost claims or automatic permission to switch models.

| Role / work | GPT default | Gemini default |
| --- | --- | --- |
| Routine planning | GPT-6.2 Sol Medium | Gemini 4 Neon Medium |
| Complex / high-risk planning | GPT-6.2 Sol High | Gemini 4 Neon High |
| Ordinary implementation and tests | GPT-6.1 Terra Low/Medium | Gemini 4 Hydrogen Medium |
| Web research | GPT-6 Luna Medium | Gemini Helium Medium |
| Local file location, mechanical edits or packaging | GPT-6 Luna Medium | Gemini 4 Hydrogen Low |
| Exception: difficult core implementation (permissions, transactions, migration, concurrency) | GPT-6.2 Sol High | Gemini 4 Neon High |
| Independent review | GPT-6.2 Sol High | Gemini 4 Neon High |

Do not default to Extra High/Extra for planning or review; High is sufficient as the default ceiling. Higher effort is opt-in only with explicit user approval. Prefer Terra Low for clear implementation, Medium when coding/testing needs more reasoning; Hydrogen Medium is the routine Gemini executor. Use Luna Medium or Hydrogen Low for local discovery; do not spend a strong model on mechanical work merely because the overall project is L3. Escalate difficult core execution only with concrete evidence or a justified risk/capability requirement recorded by the Planner in the approved route. For authorized Gemini web research prefer gemini-helium-medium. Never invoke Gemini 3.8 Flash, even as fallback; pause conflicting pins for approval. Split independent queries within the approved worker cap (at most two); verify primary sources before acceptance. A bounded lookup does not automatically require a separate agent. Preserve single-owner inheritance, independent review and all safety/verification requirements. Verify host-supported model IDs, efforts, coding tools and permissions; if unavailable, use only an authorized suitable fallback or report the block. Astra remains explicit opt-in, never automatic escalation. Do not retrospectively change approved READY routes or silently switch the active model.

Before recommending, check the dated [model reference](references/models.md) and current official host model catalogs/release or retirement notices when the list may have changed. Do not recommend retired models as defaults. Distinguish a recommendation from the actual authorized route; alternatives are not automatic fallbacks, a license to switch models, a delegation decision or permission to invoke a CLI. Keep a single approved PINNED/CAPABILITY route per execution role, authorized fallback only, actual callable model or UNKNOWN/NOT_OBSERVABLE. In a supplied approved READY plan, do not replan or silently replace its route; report an unavailable requirement and follow its authorized fallback or return to the Planner. Preserve the project's independent acceptance requirements.

If requested, additionally compare other providers; GPT and Gemini remain mandatory for plans. Mark unverified costs, access or runtime IDs as unknown. Use PINNED for an explicitly selected model and CAPABILITY for a capability requirement. Before dispatch, verify tools and access and use only authorized routes.

## Codex

Choose one author by task: Sol Medium or Neon Medium for routine planning, Sol High or Neon High for complex planning and review. The selected author can draft the complete plan; the primary verifies repository assumptions and presents it. For ordinary execution prefer Terra Low/Medium or Hydrogen Medium; local search uses Luna Medium or Hydrogen Low. Reserve Sol/Neon High execution for justified difficult core work. Astra and planning effort above High are explicit opt-ins only. Honor the project's required final reviewer. An authorized alternative can offer a second proposal. See the [model scorecard](references/model-scorecard.md).

Prefer suitable native tools. Use an external CLI only with explicit authorization for that helper and task. For CLI commands, permission checks and timeout handling, consult the [model guide](references/models.md). Preserve the session’s primary model. Use a suitable connector for structured operations and a permitted computer operator for UI work. Follow the [Codex workflow](references/codex-agents.md) for delegation and repair.

When executing for another Planner, return results to that Planner for acceptance; local checks are not a second sign-off. Honor any required independent GPT review. Record the approved reviewer ID if known, otherwise UNKNOWN. If required review is unavailable, keep acceptance pending rather than switching owners or spawning an unapproved reviewer.

## Antigravity and other standalone hosts

Antigravity can use a Gemini Planner to prepare a handoff for a GPT Executor, or use its supported native Gemini Planner/Executor pairing. A GPT Planner may also hand off to an authorized Gemini Executor. Cross-host handoffs require explicit approval and a receiving host with actual access; do not imply that Antigravity natively dispatches GPT or that Codex natively dispatches Gemini. Antigravity Orchestrator's internal handoffs are not a replacement for a project's approved READY plan, DISABLED/ENABLED decision or independent review. If the host would replan or switch workers contrary to the approved route, use an authorized compliant route or stop and report.

## Standalone DeepSeek Harness or OpenClaw

The host owns planning, implementation, validation and final review using its native models and agents. For capability-based tasks, use the current model when suitable. Cross-platform CLI dispatch belongs to Codex.

## Complexity and verification

- **L0 / DIRECT:** clear trivial operation; explicitly authorized direct action and targeted verification.
- **L1 / LIGHT:** bounded single-file change; compact plan if requested or needed; combine model recommendation rows, default one owner.
- **L2 / STANDARD:** ordinary multi-file or integration work; dependent outcomes, shared recommendations plus exceptions, full project-required verification.
- **L3 / DEEP:** genuine architecture, security, permission, consistency, migration or concurrency risk; full risk/rollback/test details, conservative execution and independent review. GPT planning/review default to Sol High; Gemini Neon High. Use risk-appropriate execution profiles; no automatic Extra High or Astra escalation.

At each task boundary, record observed results, evidence and outstanding work. Use existing project validation commands. For bug fixes, compare the same reproducer before and after when feasible. Add intermediate GPT review only for concrete high risk. At final review, check approved scope and requirements, then the focused diff, tests and regressions. Report changed files, actual results, skipped checks and remaining risks.

Lead with the result and verification, explain unfamiliar terms on first use and make the final report self-contained.

## Skill maintenance feedback

When maintaining this skill or explicitly recording workflow feedback, consult the [improvement backlog](improvements/README.md) and relevant entries. Deduplicate feedback, distinguish observed results from proposals, and verify approved changes before marking them complete. Pending feedback does not override approved task scope or active instructions. Do not scan the backlog during unrelated execution tasks.
