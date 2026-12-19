# Optional CLI model examples

These are examples from prior configurations, not availability guarantees or defaults. Provider access, model names, aliases, and reasoning settings change. Check the installed CLI help and the user's current configuration before use; do not silently change credentials, routes, settings, or model selection. `AGENTS.md` and formal task routing override these examples.

| Helper | Example configuration | How to use |
| --- | --- | --- |
| Antigravity (`agy`) | `gemini-helium-medium` | Web research; verify access and sources. |
| Antigravity (`agy`) | `gemini-4-hydrogen-medium` | Routine planning or execution; verify exact accepted model identifier and access in the active CLI. |
| DeepSeek Harness (`dsh`) | Aliyun `deepseek-v4.1-flash-1017`, max | Selected-input summaries, extraction, triage, or drafts; verify route and reasoning option in the active CLI. |

After any provider/model update, record the date, exact CLI version/help evidence, configured identifier, access check, and task-appropriate output verification here. Do not claim a route works based only on this example table.

On 2026-11-18, an Antigravity CLI listed the historical `gemini-3.8-flash-medium` via `agy models`; that is historical evidence, not current availability. The DeepSeek identifier comes from a configured provider route. Neither observation verifies an inference run. Refresh the list on model releases and verify a bounded task before promoting a new default.

The [model scorecard](model-scorecard.md) records planning candidates, benchmark settings and the November 21 connectivity checks. Use the task-specific planning choices in SKILL.md for the plan author.

## Current recommendation catalog — 2026-12-07

Official sources checked on 2026-12-07: [Antigravity model selection](https://antigravity.google/docs/models/?app=antigravity), [Antigravity CLI](https://antigravity.google/docs/cli/headless/), [OpenAI model selection](https://developers.openai.com/api/docs/guides/model-selection), [Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex). This is a dated public-documentation check, not a test of a specific account.

| Work type | GPT recommendation | Gemini recommendation | Relative resource use / reason |
| --- | --- | --- | --- |
| Web research | GPT-6 Luna Medium | Gemini Helium Medium | Verify search access |
| Local file location, simple edits, packaging | GPT-6 Luna Medium | Gemini 4 Hydrogen Low | Lower; bounded outcomes |
| Routine planning | GPT-6.2 Sol Medium | Gemini 4 Neon Medium | Moderate; dependencies and checks |
| Complex or high-risk planning | GPT-6.2 Sol High | Gemini 4 Neon High | Higher; complex decisions, no default Extra |
| Ordinary implementation and tests | GPT-6.1 Terra Low/Medium | Gemini 4 Hydrogen Medium | Lower/moderate; verify coding tools and access |
| Difficult core implementation (justified exception) | GPT-6.2 Sol High | Gemini 4 Neon High | Higher; permissions, transactions, migration, concurrency |
| Independent review | GPT-6.2 Sol High | Gemini 4 Neon High | Higher; inspect evidence |
| Browser/desktop UI | GPT-6.1 Terra Low/Medium | Gemini 4 Hydrogen Medium | Verify native UI tools and permissions |

Hydrogen is available across Antigravity plans according to current docs; Neon and Carbon require eligible plans. Neon/Hydrogen support Low, Medium, High and Extra (CLI `xhigh`). Carbon High is a documented choice; check other effort settings at runtime. User preference (2026-12-07): GPT-6.2 Sol is the default GPT Planner for all complexity levels, Medium normally and High for complex work; planning/review above High only on explicit approval. Use Terra Low/Medium or Hydrogen Medium for ordinary implementation, Luna Medium or Hydrogen Low for local discovery and mechanical work. Escalate core implementation only with justified concrete risk/capability requirements and approved routing. These are preferences, not fresh benchmarks or verified host entitlements; Astra is available only by explicit user request, not by automatic complexity escalation or fallback. Sol is also the default GPT reviewer; implementation/subagents can use other suitable non-Astra models. GPT-6.2 Astra/Sol are documented Work/Codex candidates; Terra/Luna access varies by plan/workspace. Do not assume model IDs, effort flags or account access are shared across hosts.

Antigravity consumer-model retirements on 2026-11-30 include Gemini 3.8 Flash and Gemini 4 Argon. Do not use either as a current default recommendation; historical measurements below/elsewhere remain historical. Hydrogen replaces Flash for bounded everyday work. A stale catalog or CLI example is not proof of availability. Do not alter historical records or automatically replace a previously approved PINNED route.

For every new plan, check whether the dated catalog remains current against official releases/retirements; use the host picker or `agy models` and an authorized representative probe when runtime access matters. Record current evidence or PENDING_PREFLIGHT; do not make up prices or exact IDs. Recommendations are not authorization to call models or external helpers.

## Runtime verification and routing labels

A model name in a CLI catalog is not evidence that the active session can call it
or that it has the tools and permissions needed for the task. Verify both at use
time. Record the actual callable model, or `UNKNOWN` if runtime metadata does not
reveal it. Do not change the primary model to satisfy a subtask.

- **PINNED** means the user authorized an exact model. Use it only if callable
  with the necessary permissions.
- **CAPABILITY** means the user specified capability/cost needs without an exact
  model. Select a callable model meeting them, and state which one or `UNKNOWN`.
- If the requested model is unavailable, use only an explicitly authorized
  fallback; otherwise pause the dependent subtask and report the limitation.

External CLI helpers require explicit authorization for the current task. General
preferences, installed tools, or available quota are not authorization. Do not
chain helpers or recursively delegate.


For bounded execution, use `gpt-6-luna` as a GPT example if the host offers it. For final review, name the user-selected or available GPT reviewer, such as `gpt-6.1-sol`. Confirm the runtime before reporting a review as complete. The Gemini and DeepSeek entries above are execution alternatives within the stated scopes.

### Representative CLI probe

Before an authorized substantial CLI work block, run one bounded, representative
sample using the intended mode, flags, permission boundary and output format.
Check the effective mode and permissions, usable output against the acceptance
condition, elapsed time, exit status and budget. A catalog entry or successful
process exit alone is insufficient. Record the command shape without secrets and
mark unavailable usage or cost UNKNOWN. For document batches, open and compare
the sample output before processing the remainder.

If the probe fails or times out, record the actual result and whether the
backend stopped. Follow the [ownership transfer rule](../SKILL.md#plan-and-approval) before reassignment.
Use only an approved same-scope fallback; otherwise block the dependent work.
Distinguish certificate trust failures from transient interruptions. Keep certificate
verification enabled and retry only recoverable errors within the approved limit.
Keep independent authorized work moving. Do not add probes for trivial tasks
when current evidence already establishes the required capability.

### Optional Antigravity planning helper

For a bounded planning/search task only, the documented invocation is:

```sh
agy -p "$task" --model "$model" --mode plan --sandbox --output-format json --print-timeout 60s
```

`--mode plan` and `--sandbox` do not prove read-only behavior. Inspect the CLI's current help and sandbox semantics, constrain the prompt to planning, and do not grant write/delegation steps. Treat output as a draft for Codex to verify.

### Optional DeepSeek Harness helper

For bounded work on selected input, the documented invocation is:

```sh
timeout 60s dsh headless --patch "$patch" --permission-mode read-only --approval-policy never - < task.txt
```

Use a task-specific outer timeout suitable for the job. The example uses GNU timeout. On hosts without it, set the deadline in the process runner. After timeout, verify backend termination before reassigning any writable work. Confirm the installed CLI's flags and route first. `--permission-mode read-only` constrains the helper session; the outer environment remains authoritative. Feed only the minimum selected input, inspect the result, and do not let the helper execute, delegate, or invoke another AI.
