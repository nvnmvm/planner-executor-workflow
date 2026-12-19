# 规划技能 · Planner–Executor Workflow

每次计划分别推荐 GPT 和 Gemini 的 Planner、Executor、Reviewer 及实际子任务模型和档位，写明理由、成本、工具、可用性、首选及适用宿主组合。成本优先：规划 Sol Medium/High 或 Neon Medium/High（默认最高 High）；普通执行 Terra Low/Medium 或 Hydrogen Medium；网页检索 Luna Medium 或 Gemini Helium Medium；本地查找与打包 Luna Medium 或 Hydrogen Low；高风险核心执行有理由才用 Sol High 或 Neon High。验收 Sol High / Neon High，保持项目验收责任。超过规划/验收 High 或使用 Astra 仅用户明确批准，不自动升级。[模型测评与任务分配](references/model-scorecard.md)

简体中文 · [English](README.en.md)

**Skill（技能）是一套 AI 助手可以按需读取的工作说明。** 这个 Skill 用于编码任务。你可以给助手一个需求，也可以交给它一份已有计划。它会用当前平台已有的工具和权限完成修改、测试和审查。

## 分级规划

L0 DIRECT：明确授权的简单操作直接处理；L1 LIGHT：合并相同角色推荐、单执行者轻量方案；L2 STANDARD：依赖、责任、模型配置及完整验证；L3 DEEP：保留风险、回滚、完整验收。GPT/Gemini 推荐按实际 owner 定义共享配置，子任务明确继承，只有例外才单列；一个结果对应一步时合并展示，不删正式 TASK 的必填字段。审批、安全和独立验收不因压缩而改变。

## 实际场景：给个人网站加深色模式

你在 Codex 里说「用规划技能规划一下给个人网站加深色模式」。助手先给出方案，等你确认：

以下是演示，展示计划与验收写法。

| 子任务 | 难度 | GPT 推荐 | Gemini 推荐 | 验收 |
| --- | --- | --- | --- | --- |
| 找出颜色定义和主题入口 | 低 | GPT-6 Luna Medium | Gemini 4 Hydrogen Low | 列出相关文件和现有主题逻辑 |
| 实现切换并保存偏好 | 中 | GPT-6.1 Terra Medium | Gemini 4 Hydrogen Medium | 切换生效，刷新后保留选择 |
| 检查两种主题的可读性 | 中 | GPT-6.1 Terra Medium | Gemini 4 Hydrogen Medium（需 UI 权限） | 链接、文本和焦点状态清晰可见 |

演示：Planner Sol Medium / Neon Medium；Executor Terra Medium / Hydrogen Medium；Reviewer Sol High / Neon High，按项目要求由 GPT 完成正式验收。低至中等相对成本，实际权限与价格待核；Codex 首选原生 GPT，Antigravity 可选原生 Gemini 或经批准交接给 GPT。完整任务单还需注明各角色实际路由、理由、工具与授权。

说「按方案执行」可以在当前会话开工。如果想换到另一台电脑执行，就说「按这个方案执行，上传到项目闭环」，把确认版交给相应项目的执行端。[项目闭环](https://github.com/nvnmvm/ai-xiangmu-bihuan) · [计划交接模板](references/web-plan-handoff.md)

实现主题切换可首选 GPT-6.1 Terra Medium 或 Gemini 4 Hydrogen Medium，因为改动范围明确且有具体验收步骤。实际路由由获批计划决定；备用模型仅在获批切换条件下调用。

## 安装与快速开始

需要先安装 Git 和你准备使用的助手。下面的克隆命令用于首次安装。已经通过 Git 安装的用户可在对应目录运行 `git pull --ff-only` 更新。

### Codex

在对话里发「用 `$skill-installer` 安装 GitHub 仓库 `nvnmvm/planner-executor-workflow` 根目录的 Skill」。也可以用下面的终端命令。安装后重新打开 Codex，输入 `$planner-executor-workflow` 试用。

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

进入当前助手的工作区，把仓库克隆到下面的位置。安装后，在该工作区发「用 planner-executor-workflow 规划这个任务」。

```sh
git clone https://github.com/nvnmvm/planner-executor-workflow.git skills/planner-executor-workflow
```

### DeepSeek Harness

把仓库克隆到当前会话可读取的位置，然后发「读取 `planner-executor-workflow/SKILL.md`，按 DeepSeek Harness 独立运行的流程规划这个任务」。

安装写法参考 [OpenAI Skills](https://github.com/openai/skills#installing-a-skill) 和 [OpenClaw 工作区技能指南](https://docs.openclaw.ai/tools/skills)。

## 不同平台怎么分工

| 从哪里发起 | 谁来完成 |
| --- | --- |
| Codex | Codex 负责规划。如果 Codex 按另一位 Planner 的计划担任 Executor，正式验收仍由原 Planner 负责。原生委派须确认模型可调用且权限合适；外部 CLI 须获得针对本任务的明确授权。 |
| Antigravity | Gemini 可规划并交接给 GPT Executor，或使用获批的原生 Gemini 路线；不能假定内置跨厂商调度，已批准 READY 计划不自动重做。 |
| DeepSeek Harness 或 OpenClaw | 当前平台用自身能力完成工作，并遵守上述计划确认要求。按 CAPABILITY 选择时，当前模型满足要求就继续使用。 |
| 经 Codex 授权的 CLI 助手 | 只完成指定的有限子任务并交回证据，不继续递归委派。 |

项目自身的规则和正式任务单优先。模型出现在列表中不代表当前会话能调用它，也不代表它拥有所需工具和权限。模型路由应标为 PINNED（已授权的准确型号）或 CAPABILITY（能力要求），并报告实际型号或 UNKNOWN。只能使用明确授权的备用方案，不要擅自更换主模型。[工作规则与 CLI 示例](SKILL.md)

## 怎样在 Codex 里点名外部助手

针对当前任务明确说出助手名称和任务范围。Codex 会先确认访问权限，只执行获准范围，并检查返回结果。

- “这一步用 Antigravity 的 Gemini Helium Medium 查一下这个参数的官方文档，附上来源。” Codex 用 `agy models` 核对型号，再通过 `agy -p` 的 `--model` 参数指定模型。
- “用 DeepSeek Harness 的阿里云 Flash 模型，从这段日志里提取错误信息。” Codex 通过 `dsh headless --patch` 选择已配置的提供商和模型，把日志片段从标准输入传入。

## 模型怎么更新

模型 ID、推理档位和带日期的验证记录集中维护在模型参考文件里。新模型发布后，先查 CLI 能识别的型号，再用一个有代表性的小任务验证调用结果，之后再决定是否更换默认模型。[模型参考](references/models.md)

## 工作流改进意见

[改进意见库](improvements/README.md) 用于记录实际使用经验、待评估建议和验证结果。维护本 Skill 时按索引检查相关条目；未验证建议不作为生效规则。

## 更新、卸载与许可证

首次安装需要 Git 和能读取技能目录的宿主。Git 克隆安装可在技能目录执行 `git pull --ff-only` 更新。用安装器安装的副本按该安装器的流程更新。卸载时将该技能目录移出宿主的技能搜索路径，再重开会话。若 DeepSeek Harness 通过显式路径读取，移除该引用即可。

[宿主能力表](references/host-capabilities.md)列出三种宿主需要现场核对的能力。技能提供指令，实际分配与执行依赖宿主工具。

三个难度示例：README 错别字直接修正；单文件 Bug 由同一人复现、修复和重测；上面的跨模块深色模式先确认，再执行，记录刷新后的主题选择和键盘检查结果，最后交 GPT 核对需求和证据。

许可证待作者选择。可考虑 MIT（简短的宽松许可证）或 Apache-2.0（含明确专利条款），公开复用前应先核对第三方内容与相应授权。
