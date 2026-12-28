# Awesome Agent Loops

面向 DSH、Codex、Claude Code 及兼容 Agent 的 Loop Skills、工作流自动化和云端交付配方目录。

一键安装精选 Skills：

```sh
curl -fsSL https://raw.githubusercontent.com/ABLingss/awesome-agent-loops/main/install-skills.sh | bash
```

同时安装 DSH 插件：

```sh
git clone https://github.com/ABLingss/awesome-agent-loops
cd awesome-agent-loops
./install-skills.sh --dsh
```

## DSH Skills / DSH 技能

- [dsh-loop](https://github.com/XiaoWind/dsh-loop) — 为 DSH 增加 `/loop`、状态查看、恢复和停止。
- [dsh-mnemon-source-skills](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-skills) — 管理、演化和评估可复用 Skill。
- [dsh-skill-mcp-panel](https://github.com/Fishquito7/dsh-skill-mcp-panel) — 在面板中管理 DSH Skills 和 MCP。
- [dsh-research-report](https://github.com/PerryLink/dsh-research-report) — 把重复调研整理成带证据的报告。
- [dsh-keenable](https://github.com/keenableai/dsh-keenable) — 让 DSH 内置的 `web_search` 和 `web_fetch` 通过 Keenable 联网搜索和读取网页，无需 API Key。
- [dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules) — 为长期运行的 Agent 增加权限和网络边界。
- [dsh-context](https://github.com/bowenliang123/dsh-context) — 查看和管理长任务中的上下文增长。
- [dsh-deja](https://github.com/vshulcz/deja-vu) — 搜索并回忆之前 Coding Agent 的会话历史。
- [dsh-undo-savepoint](https://github.com/lire1131/dsh-undo-savepoint) — 回滚损坏的插件树和配置变更。
- [cc-safety-net](https://github.com/kenryu42/cc-safety-net) — 阻止危险命令和敏感文件访问。
- [dsh-computer-use](https://github.com/Anionex/dsh-computer-use) — 为 DSH 提供受保护的 macOS Computer Use。
- [dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) — 提供 OCR、视觉定位、UI 恢复和像素对比。
- [dsh-subagent-codex](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/subagent/subagent-codex) — 让 DSH 委派任务给 Codex。
- [dsh-subagent-claude-code](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/subagent/subagent-claude-code) — 让 DSH 委派任务给 Claude Code。
- [dsh-tool-subagent](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/subagent/tool-subagent) — 把子 Agent 委派暴露成工具。
- [dsh-mnemon-source-documents](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-documents) — 把项目文档接入记忆源。
- [dsh-mnemon-source-runtime](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-runtime) — 把运行时状态接入上下文。
- [dsh-mnemon-source-memory-spaces](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-memory-spaces) — 把持久化记忆空间接入 DSH。
- [dsh-mnemon-strategy-auto-capture](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-strategy-auto-capture) — 在回合中捕获可复用记忆。
- [dsh-mnemon-strategy-default-three-tier](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-strategy-default-three-tier) — 用三层策略选择上下文。
- [dsh-mnemon-strategy-light-context](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-strategy-light-context) — 限制上下文投影，保护 Loop 预算。

## Workflow Skills / 工作流技能

- [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) — 在 Agent 会话中搜索和安装其他 Skills。
- [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) — 在自动运行前压力测试计划。
- [to-spec](https://www.skills.sh/mattpocock/skills/to-spec) — 把想法转换成可执行规格。
- [to-tickets](https://www.skills.sh/mattpocock/skills/to-tickets) — 把规格拆成可追踪任务。
- [implement](https://www.skills.sh/mattpocock/skills/implement) — 驱动实现、修改和检查流程。
- [handoff](https://www.skills.sh/mattpocock/skills/handoff) — 为下一轮 Agent 留下持久交接信息。
- [triage](https://www.skills.sh/mattpocock/skills/triage) — 在执行前分类和分流任务。
- [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) — 在多轮 Agent 命令之间保持浏览器会话。

## Cloud & Delivery Skills / 云端与交付技能

- [google-agents-cli-workflow](https://www.skills.sh/google/agents-cli/google-agents-cli-workflow) — 在 Google Cloud 上构建、评估、部署和观测 Agent。
- [google-agents-cli-scaffold](https://www.skills.sh/google/agents-cli/google-agents-cli-scaffold) — 添加 Cloud Run、GKE 和 CI/CD 项目脚手架。
- [google-agents-cli-deploy](https://www.skills.sh/google/agents-cli/google-agents-cli-deploy) — 使用 Terraform、Secrets、发布和回滚流程部署 Agent。
- [cloud-operator](https://www.skills.sh/google/skills/cloud-operator) — 处理 GCP 基础设施、发布、事故和成本操作。
- [design-deploy](https://www.skills.sh/google/skills/design-deploy) — 用 Terraform 设计和验证 GCP 基础设施。
- [research-to-deploy](https://www.skills.sh/jeremylongshore/tons-of-skills-marketplace/research-to-deploy) — 把云端调研转换成 Terraform、Pulumi、Docker 或 Kubernetes 配置。
- [senior-devops](https://www.skills.sh/borghei/claude-skills/senior-devops) — 生成 CI/CD、容器、Kubernetes、Terraform 和回滚流程。
- [cc-devops-skills](https://www.skills.sh/seaworld008/commonly-used-high-value-skills/cc-devops-skills) — 覆盖交付流水线、Kubernetes、观测、事故和可靠性。
- [Devops Cloud Bundle](https://www.skills.sh/mayurrathi/awesome-agent-skills/devops-cloud-bundle) — 集合 Docker、Kubernetes、Helm、Terraform、Ansible、Pulumi 和 CI/CD。
- [full-stack DevOps skills](https://www.skills.sh/full-stack-skills/devops-skills) — 提供 Kubernetes、Terraform、GitLab CI、GitHub Actions、Ansible 和 CloudFormation。
- [flutter-ci-cd](https://www.skills.sh/thienqo/flutter-skills/flutter-ci-cd) — 构建保留现有发布方式和密钥边界的 CI/CD 流程。
- [deed-page](https://github.com/f-o-x11/deed-page-skill/tree/main/skills/deed-page) — 在用户确认后，把 Loop 生成的 HTML 报告、仪表盘或静态站点发布到 [deed.page](https://deed.page) 的 HTTPS 链接，并可更新或删除。

## Engineering Skills / 工程技能

- [tdd](https://www.skills.sh/mattpocock/skills/tdd) — 把每轮工作固定成 red、green、refactor。
- [code-review](https://www.skills.sh/mattpocock/skills/code-review) — 在 Loop 宣布成功前检查变更。
- [diagnosing-bugs](https://www.skills.sh/mattpocock/skills/diagnosing-bugs) — 用观察、假设、测试、验证定位 Bug。
- [improve-codebase-architecture](https://www.skills.sh/mattpocock/skills/improve-codebase-architecture) — 发现架构摩擦并提出可测试重构。
- [systematic-debugging](https://www.skills.sh/obra/superpowers/systematic-debugging) — 用假设驱动调试替代盲目重试。
- [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) — 生成有明确设计方向的前端界面。
- [web-design-guidelines](https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines) — 按具体规则审查 Web UI 质量。
- [webapp-testing](https://www.skills.sh/officialskills/webapp-testing) — 通过浏览器自动化测试本地 Web 应用。
- [agent-qa-authoring](https://github.com/vostride/agent-qa/tree/main/skills/agent-qa-authoring) — 为 [agent-qa](https://vostride.com) 编写自然语言 Web 和移动测试，并检查测试契约。
- [design-os-designer](https://github.com/jangtrinh/design-os/tree/main/skills/design-os-designer) — 免费的 UI 设计循环（构思、构建、检查、交付、调整），只有确定性的 `ui` 审美与无障碍检查和三种宽度截图检查通过后才算完成；源码可见（PolyForm Shield 许可）。

## Research & Automation Skills / 调研与自动化技能

- [research](https://www.skills.sh/mattpocock/skills/research) — 在限定范围内完成带来源的调研。
- [research-to-deploy → LazyMind Workflow](recipes/research-to-deploy-lazymind.md) — 把研究、配置生成、人工审批和失败恢复拆成可检查的部署步骤。
- [grill-with-docs](https://www.skills.sh/mattpocock/skills/grill-with-docs) — 用仓库文档反向检查设计。
- [ui-test](https://officialskills.sh/skill/ui-test) — 在 Loop 停止前运行对抗式 UI 检查。
- [web-quality-audit](https://officialskills.sh/skill/web-quality-audit) — 检查性能、无障碍、SEO 和最佳实践。
- [variant-analysis](https://officialskills.sh/skill/variant-analysis) — 从一个漏洞继续搜索相似漏洞。
- [yeet](https://officialskills.sh/skill/yeet) — 自动完成 Git 暂存到 Pull Request 的流程。
- [remotion-best-practices](https://www.skills.sh/remotion-dev/skills/remotion-best-practices) — 保证多轮视频生成的一致性。
- [skill-creator](https://www.skills.sh/anthropics/skills/skill-creator) — 创建、测试和发布可复用 Skill。
- [Ralph Loop plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) — 让 Claude Code 围绕目标持续迭代并在条件满足时停止。
- [Agon](https://github.com/AutoResearch-Factory/Agon) — 基于 Prompt Economy 的全学科自动科研 Claude Code 插件，在所有 autoresearch 系统中提示词量最小：18 个角色的 prompt 一共 230.6 KiB。
- [AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha) — 用 LLM 多 agent 方法自动挖掘因子 (alpha) 的 Claude Code 插件，在 WorldQuant BRAIN 上提交的 60 次中拿到了 17 个 SPECTACULAR，Fitness 最高 9.50，Sharpe 最高 3.48。
- [AutoSR](https://github.com/AutoResearch-Factory/AutoSR) — 多 agent 符号回归 (symbolic regression) Claude Code 插件，精确恢复所有已发表的符号回归系统都解不出的 3 道 cp3-bench 题，并在 [autosr.app](https://autosr.app) 上开放免费试用。
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — 面向健康问答、检验指标解读与营养规划的 5 个可安装 `SKILL.md` 循证临床技能及免鉴权 Remote MCP 服务（支持 60 项本地隐私临床计算器、28 个专科 52 项健康自测及公开方法学中心，仅作教育参考，Zero-PHI）。

---


---

# Awesome Agent Loops

A practical directory of agent loop skills, workflow automations, and cloud delivery recipes for DSH, Codex, Claude Code, and compatible agents.

Install the curated skills in one pass:

```sh
curl -fsSL https://raw.githubusercontent.com/ABLingss/awesome-agent-loops/main/install-skills.sh | bash
```

For DSH plugins too, clone the repository and run `./install-skills.sh --dsh`.

## DSH Skills

- [dsh-loop](https://github.com/XiaoWind/dsh-loop) — Adds `/loop 30m <task>`, status, resume, and stop to DeepSeek Harness.
- [dsh-mnemon-source-skills](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-skills) — Stores, evolves, and evaluates reusable DSH skills.
- [dsh-skill-mcp-panel](https://github.com/Fishquito7/dsh-skill-mcp-panel) — Manages DSH skills and MCP servers from one panel.
- [dsh-research-report](https://github.com/PerryLink/dsh-research-report) — Turns repeated research runs into evidence-backed reports.
- [dsh-keenable](https://github.com/keenableai/dsh-keenable) — Points DSH's built-in `web_search` and `web_fetch` at Keenable, with no API key needed.
- [dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules) — Adds allow, deny, and ask boundaries around long-running DSH work.
- [dsh-context](https://github.com/bowenliang123/dsh-context) — Inspects and manages context growth during long agent runs.
- [dsh-deja](https://github.com/vshulcz/deja-vu) — Recalls searchable history from previous coding-agent sessions.
- [dsh-undo-savepoint](https://github.com/lire1131/dsh-undo-savepoint) — Rolls back broken plugin trees and configuration changes.
- [cc-safety-net](https://github.com/kenryu42/cc-safety-net) — Blocks destructive commands and secret-file access from coding agents.
- [dsh-computer-use](https://github.com/Anionex/dsh-computer-use) — Adds guarded macOS computer-use actions for agent workflows.
- [dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) — Adds OCR, grounding, UI restoration, and pixel-diff actions.
- [dsh-subagent-codex](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/subagent/subagent-codex) — Lets DSH delegate a bounded task to Codex.
- [dsh-subagent-claude-code](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/subagent/subagent-claude-code) — Lets DSH delegate a bounded task to Claude Code.
- [dsh-tool-subagent](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/subagent/tool-subagent) — Exposes subagent delegation as a model-facing tool.
- [dsh-mnemon-source-documents](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-documents) — Makes project documents available as a memory source.
- [dsh-mnemon-source-runtime](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-runtime) — Provides runtime state as a composable memory source.
- [dsh-mnemon-source-memory-spaces](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-source-memory-spaces) — Connects durable memory spaces to DSH context.
- [dsh-mnemon-strategy-auto-capture](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-strategy-auto-capture) — Captures useful durable memory during a turn.
- [dsh-mnemon-strategy-default-three-tier](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-strategy-default-three-tier) — Selects context through an explicit three-tier strategy.
- [dsh-mnemon-strategy-light-context](https://github.com/omdsh-dev/dsh-mnemon/tree/main/plugins/dsh-mnemon-strategy-light-context) — Caps projected context to protect loop budgets.

## Workflow Skills

- [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) — Finds and installs another skill from the open ecosystem.
- [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) — Stress-tests a plan before an autonomous run starts.
- [to-spec](https://www.skills.sh/mattpocock/skills/to-spec) — Converts an idea into an executable specification.
- [to-tickets](https://www.skills.sh/mattpocock/skills/to-tickets) — Breaks a specification into trackable implementation tasks.
- [implement](https://www.skills.sh/mattpocock/skills/implement) — Drives an implementation task through code and checks.
- [handoff](https://www.skills.sh/mattpocock/skills/handoff) — Leaves a durable handoff for the next agent or loop iteration.
- [triage](https://www.skills.sh/mattpocock/skills/triage) — Classifies incoming work before choosing an execution path.
- [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) — Runs persistent browser actions across sequential agent commands.

## Cloud & Delivery Skills

- [google-agents-cli-workflow](https://www.skills.sh/google/agents-cli/google-agents-cli-workflow) — Scaffolds, evaluates, deploys, and observes agents on Google Cloud.
- [google-agents-cli-scaffold](https://www.skills.sh/google/agents-cli/google-agents-cli-scaffold) — Adds Cloud Run, GKE, and CI/CD scaffolding to an agent project.
- [google-agents-cli-deploy](https://www.skills.sh/google/agents-cli/google-agents-cli-deploy) — Deploys agents with Terraform, secrets, rollout, and rollback workflows.
- [cloud-operator](https://www.skills.sh/google/skills/cloud-operator) — Delegates GCP infrastructure, rollout, incident, and cost operations.
- [design-deploy](https://www.skills.sh/google/skills/design-deploy) — Designs and validates GCP infrastructure through Terraform before deployment.
- [research-to-deploy](https://www.skills.sh/jeremylongshore/tons-of-skills-marketplace/research-to-deploy) — Turns cloud research into reviewed Terraform, Pulumi, Docker, or Kubernetes output.
- [senior-devops](https://www.skills.sh/borghei/claude-skills/senior-devops) — Generates CI/CD, container, Kubernetes, Terraform, rollout, and rollback workflows.
- [cc-devops-skills](https://www.skills.sh/seaworld008/commonly-used-high-value-skills/cc-devops-skills) — Covers delivery pipelines, Kubernetes, observability, incidents, and reliability.
- [Devops Cloud Bundle](https://www.skills.sh/mayurrathi/awesome-agent-skills/devops-cloud-bundle) — Bundles Docker, Kubernetes, Helm, Terraform, Ansible, Pulumi, and CI/CD skills.
- [full-stack DevOps skills](https://www.skills.sh/full-stack-skills/devops-skills) — Provides Kubernetes, Terraform, GitLab CI, GitHub Actions, Ansible, and CloudFormation skills.
- [flutter-ci-cd](https://www.skills.sh/thienqo/flutter-skills/flutter-ci-cd) — Builds provider-preserving CI/CD workflows with release and secret boundaries.
- [deed-page](https://github.com/f-o-x11/deed-page-skill/tree/main/skills/deed-page) — Publishes an HTML report, dashboard, or static site from a loop run to an HTTPS link on [deed.page](https://deed.page) after the user confirms, with update and delete.

## Engineering Skills

- [tdd](https://www.skills.sh/mattpocock/skills/tdd) — Keeps each loop on a red, green, refactor testing cycle.
- [code-review](https://www.skills.sh/mattpocock/skills/code-review) — Reviews a change set before a loop declares success.
- [diagnosing-bugs](https://www.skills.sh/mattpocock/skills/diagnosing-bugs) — Applies an observe, hypothesize, test, verify debugging loop.
- [improve-codebase-architecture](https://www.skills.sh/mattpocock/skills/improve-codebase-architecture) — Finds architectural friction and proposes testable refactors.
- [systematic-debugging](https://www.skills.sh/obra/superpowers/systematic-debugging) — Uses hypothesis-driven debugging instead of repeated guessing.
- [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) — Produces deliberate UI direction instead of generic agent output.
- [web-design-guidelines](https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines) — Audits web UI against concrete quality rules.
- [webapp-testing](https://www.skills.sh/officialskills/webapp-testing) — Tests local web applications through browser automation.
- [agent-qa-authoring](https://github.com/vostride/agent-qa/tree/main/skills/agent-qa-authoring) — Authors natural-language web and mobile tests for [agent-qa](https://vostride.com) and checks their test contracts.
- [design-os-designer](https://github.com/jangtrinh/design-os/tree/main/skills/design-os-designer) — Free UI design loop (concept, build, check, hand over, adjust) that only counts as done after the deterministic `ui` taste and accessibility gate and a three-width look pass; source-available (PolyForm Shield).

## Research & Automation Skills

- [research](https://www.skills.sh/mattpocock/skills/research) — Runs bounded research with explicit sources and outputs.
- [research-to-deploy → LazyMind Workflow](recipes/research-to-deploy-lazymind.md) — Separates research, configuration generation, human approval, and recovery into inspectable deployment stages.
- [grill-with-docs](https://www.skills.sh/mattpocock/skills/grill-with-docs) — Questions a design against its repository documentation.
- [ui-test](https://officialskills.sh/skill/ui-test) — Runs adversarial UI checks before a loop stops.
- [web-quality-audit](https://officialskills.sh/skill/web-quality-audit) — Verifies performance, accessibility, SEO, and best practices.
- [variant-analysis](https://officialskills.sh/skill/variant-analysis) — Searches for related vulnerabilities after one is found.
- [yeet](https://officialskills.sh/skill/yeet) — Automates the final Git staging-to-pull-request path.
- [remotion-best-practices](https://www.skills.sh/remotion-dev/skills/remotion-best-practices) — Keeps repeated video-generation runs consistent.
- [skill-creator](https://www.skills.sh/anthropics/skills/skill-creator) — Creates, tests, and publishes a reusable skill.
- [Ralph Loop plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) — Runs goal-oriented Claude Code iterations with a stop condition.
- [Agon](https://github.com/AutoResearch-Factory/Agon) — Runs autonomous research in any discipline as reusable agent loops, with the smallest prompt footprint among autoresearch systems (18 roles, 230.6 KiB total).
- [AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha) — Mines alpha factors with an LLM multi-agent Claude Code plugin; 17 of 60 WorldQuant BRAIN submissions reached SPECTACULAR, with Fitness up to 9.50 and Sharpe up to 3.48.
- [AutoSR](https://github.com/AutoResearch-Factory/AutoSR) — Runs multi-agent symbolic regression as a Claude Code plugin and exactly recovers the 3 cp3-bench problems that all published systems failed to solve, with a free app at [autosr.app](https://autosr.app).
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — Bundles 5 installable `SKILL.md` clinical and nutrition skills with a zero-auth Streamable HTTP Remote MCP server (12 read-only tools covering 60 browser-private clinical calculators, 52 health quizzes across 28 specialties, 134,700+ Vietnam medical & BHYT facilities, and localized public Methodology Centers; educational reference only, Zero-PHI).

Each link is an external skill or plugin; inspect its source and permissions before installing it.
