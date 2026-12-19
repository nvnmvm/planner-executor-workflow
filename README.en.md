# Planner–Executor Workflow · 规划技能

Every plan provides both GPT and Gemini recommendations by Planner, Executor, Reviewer, applicable subagent role and actual subtask, with reasoning effort, fit, cost, tools/host, availability and a preferred route. Prefer the lowest sufficient cost: plan with Sol Medium/High or Neon Medium/High (default ceiling High), execute ordinary changes with Terra Low/Medium or Hydrogen Medium, and use Luna Medium or Helium Medium for web research and Luna Medium or Hydrogen Low for local lookup or packaging. Reserve Sol High/Neon High execution for justified difficult core work; review with Sol High/Neon High, preserving project-required acceptance. Astra and planning/review effort above High require explicit user approval. [Model scores and task routing](references/model-scorecard.md)

English · [简体中文](README.md)

A **skill** is a set of instructions an AI assistant can load for a particular kind of task. This skill helps a coding assistant take a change from a request or an existing plan through implementation, tests, and review. It uses the tools and permissions already available in the host.

## Proportional planning

L0 DIRECT: authorized trivial work, no formal plan. L1 LIGHT: compact plan with combined matching role recommendations and one owner by default. L2 STANDARD: dependent outcomes, ownership, routing and full validation. L3 DEEP: retain risk gates, rollback, and independent acceptance. Define dual GPT/Gemini profiles once per owner, explicitly inherit them for subtasks, and record justified exceptions only. Merge one-to-one outcome/step presentation without dropping project-required fields, approvals, safety or checks.

## Example: Add dark mode to a personal website

Ask Codex to “Use the Planner–Executor Skill to plan dark mode for my website.” It presents a plan for your approval:

Illustrative walkthrough. The checks below describe expected evidence.

| Subtask | Difficulty | GPT recommendation | Gemini recommendation | Acceptance check |
| --- | --- | --- | --- | --- |
| Locate color definitions and theme entry points | Low | GPT-6 Luna Medium | Gemini 4 Hydrogen Low | Identify the relevant files and existing theme logic |
| Add a toggle and persist the preference | Medium | GPT-6.1 Terra Medium | Gemini 4 Hydrogen Medium | Switching works and survives a reload |
| Check readability in both themes | Medium | GPT-6.1 Terra Medium | Gemini 4 Hydrogen Medium (requires UI tools) | Links, text, and focus states are clearly visible |

Illustrative roles: Planner Sol Medium / Neon Medium, Executor Terra Medium / Hydrogen Medium, Reviewer Sol High / Neon High. Relative cost low to medium; actual access and prices unverified. Prefer native GPT in Codex or native Gemini in Antigravity; an approved cross-host handoff is also possible. The full plan records reasons, tools, authorized route and acceptance owner.

Say “Execute this plan” to start in the current session. To hand it off, say “Execute this plan and upload it to 项目闭环” so the next host can read the confirmed task. [Project workspace](https://github.com/nvnmvm/ai-xiangmu-bihuan) · [Plan handoff template](references/web-plan-handoff.md)

For the implementation, recommend GPT-6.1 Terra Medium or Gemini 4 Hydrogen Medium for a bounded edit with existing tests. Only an explicitly authorized fallback with a concrete switching condition may be used. Keep the project-required independent acceptance.

## Installation and quick start

Install Git and the assistant you intend to use. The clone commands below are for a first install. Update an existing Git installation with `git pull --ff-only` from its skill directory.

### Codex

Ask Codex to “Use `$skill-installer` to install the root skill from `nvnmvm/planner-executor-workflow`,” or run the terminal commands below. Reopen Codex after installation and try `$planner-executor-workflow`.

**macOS / Linux**

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/nvnmvm/planner-executor-workflow.git "${CODEX_HOME:-$HOME/.codex}/skills/planner-executor-workflow"
```

**Windows PowerShell**

```powershell
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skillDirectory = Join-Path $codexRoot 'skills'
New-Item -ItemType Directory -Force -Path $skillDirectory | Out-Null
git clone https://github.com/nvnmvm/planner-executor-workflow.git (Join-Path $skillDirectory 'planner-executor-workflow')
```

### OpenClaw

From the active assistant workspace, clone the repository as shown below. Then ask the assistant in that workspace to use `planner-executor-workflow`.

```sh
git clone https://github.com/nvnmvm/planner-executor-workflow.git skills/planner-executor-workflow
```

### DeepSeek Harness

Clone the repository to a location accessible to the session. Ask it to “Read `planner-executor-workflow/SKILL.md` and plan this task using the standalone DeepSeek Harness workflow.”

Installation references: [OpenAI Skills](https://github.com/openai/skills#installing-a-skill) and the [OpenClaw workspace skills guide](https://docs.openclaw.ai/tools/skills).

## How the hosts divide the work

| Where you start | Who does the work |
| --- | --- |
| Codex | Codex may plan locally. When executing for another Planner, Codex returns evidence to that Planner for acceptance. Native delegation requires a callable model and suitable permissions. External CLI helpers require explicit authorization for this task. |
| Antigravity | Gemini can plan for a GPT Executor via approved handoff, or use an authorized native Gemini route. Do not assume built-in cross-provider dispatch or replan an approved READY task. |
| DeepSeek Harness or OpenClaw | The active host performs its own workflow using its native capabilities; follow the plan approval gate above. |
| Codex-authorized CLI helper | Handles only its named bounded subtask and returns evidence. It never delegates recursively. |

When Codex acts as Executor under a plan from another Planner, that original Planner retains formal acceptance. Project instructions and formal task plans take priority over the skill's defaults. A model appearing in a catalog does not prove it is callable or has required tools/permissions. State model routing as PINNED (exact authorized model) or CAPABILITY (requirements), and report the actual model or UNKNOWN. Use only an explicitly authorized fallback; do not force a primary-model change. [Workflow and CLI examples](SKILL.md)

## Request an external helper from Codex

Name the helper and job explicitly for this task. Codex verifies access, uses only the authorized scope, and reviews the result.

- “Use Antigravity with Gemini Helium Medium to look up the official documentation for this flag and give me the source.” Codex checks the model ID with `agy models` and passes it to `agy -p` via `--model`.
- “Use DeepSeek Harness with my configured Aliyun Flash model to extract the errors from this excerpt.” Codex selects the provider/model overlay with `dsh headless --patch` and sends the excerpt on standard input.

## Model updates

Keep provider-specific model IDs, reasoning settings, and dated verification evidence in the model reference. When a model changes, check what the CLI exposes and run a small representative task before changing a default. [Model reference](references/models.md)

## Workflow improvements

The [improvement backlog](improvements/README.md) records sanitized workflow observations, proposed changes, and validation evidence. Consult relevant entries when maintaining this skill; pending proposals are not active execution rules.

## Update, uninstall and licensing

Install with Git and a host that can read the skill directory. Update a Git clone with `git pull --ff-only` in that directory. For an installer-managed copy, follow its update procedure. To uninstall, move the skill directory out of the host’s skill search path and start a new session. If DeepSeek Harness reads the file by explicit path, remove that reference.

See the [host capability matrix](references/host-capabilities.md) for checks across all three hosts. The skill supplies instructions. The host supplies tools and dispatch.

Three examples: fix a README typo directly. For a single-file bug, one agent reproduces, fixes and retests it. For the cross-module dark mode example above, obtain approval, implement the change, record reload and keyboard checks, and hand the evidence to GPT for acceptance.

The license is pending the author’s choice. MIT is a short permissive option. Apache-2.0 includes explicit patent terms. Review third-party content and its permissions before licensing the repository for reuse.
