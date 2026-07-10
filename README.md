<p align="center">
  <img alt="Project Resume Writer" src="assets/project-resume-writer-title.svg" width="720">
</p>

# Project Resume Writer

已有项目不知道怎么写简历？这个 skill 可以帮你把项目代码、文档和你的实际工作内容，提炼成可以直接写进中文简历的项目经历。

它的重点不是把 README 改写一遍塞进简历，而是先做一件事：**判断哪些东西值得写、哪些不该写**，再按你目标岗位的方向，产出克制、可信、面试官追问也答得上的技术表达。少一点"赋能闭环"，多一点"我做的是什么、怎么做的、解决了什么问题"。

它默认面向跨平台 Agent Skills，同时完整兼容 Codex 和 Claude Code。

## 兼容性

| 平台 | 支持状态 | 说明 |
|---|---|---|
| Agent Skills 标准 | 完整兼容 | 使用 `SKILL.md` + `name` / `description` + `references/`。 |
| Codex | 完整兼容 | 支持 `$CODEX_HOME` / `~/.codex/skills` 安装和 `agents/openai.yaml` UI 元信息。 |
| Claude Code | 完整兼容 | 支持 `~/.claude/skills` 和项目 `.claude/skills` 安装，可用 `/project-resume-writer` 调用。 |

## 适合做什么

- 从项目目录、代码、README、docs、配置文件里提炼简历价值点。
- 针对目标岗位方向（后端、AI Agent、算法、云原生、数据、产品等）改写表达重点。
- 生成可直接投递的简历版本，或给一份完整分析 + 多版本改写。
- 审核已有简历 bullet 的风险：避免编造指标、过度归因、泄露隐私。
- 从代码、测试和文档中提取可核证量化，并区分真实数据、代码计数与待核验估算。

## 核心工作流

1. **确认目标岗位方向**：先问你这段经历想侧重哪类岗位，没确认前不会直接出最终版。
2. **按场景渐进读取规则**：核心必读质量与风险规则，其余按需读取岗位适配、信号识别、bullet 草拟等。
3. **读取项目证据**：优先读 README、docs、配置、依赖文件、服务入口、测试和部署文件，而不是只看 README。
4. **做简历价值判断**：先判断哪些技术点值得写、哪些不建议写，再写 bullet。
5. **生成 bullet**：每个项目默认 2-4 条，每条优先 35-90 个中文字符，经过质量检查。
6. **风险检查**：避免编造数据、过度归因、泄露敏感信息，证据不足的地方标 `[待补充具体数据]`。

## 安装

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R project-resume-writer "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后重启或刷新 Codex，让 skill metadata 被重新发现。

### Claude Code

个人级安装：

```bash
mkdir -p ~/.claude/skills
cp -R project-resume-writer ~/.claude/skills/
```

项目级安装：

```bash
mkdir -p .claude/skills
cp -R project-resume-writer .claude/skills/
```

Claude Code 中可直接调用：

```text
/project-resume-writer
```

也可以让 Claude 根据 `description` 自动判断是否使用本 skill。

### 干净安装（可选）

如果从 Git 仓库复制，建议用 `rsync` 排除发布包装文件，只保留运行时必需内容：

```bash
# Codex 干净安装
rsync -av \
  --exclude ".git" \
  --exclude ".github" \
  --exclude ".DS_Store" \
  project-resume-writer/ "${CODEX_HOME:-$HOME/.codex}/skills/project-resume-writer/"

# Claude Code 个人级干净安装
rsync -av \
  --exclude ".git" \
  --exclude ".github" \
  --exclude ".DS_Store" \
  project-resume-writer/ ~/.claude/skills/project-resume-writer/
```

> 注：干净安装不复制 `.git`、`.github`、`CONTRIBUTING.md`、`SECURITY.md` 等发布包装，只保留运行时必需的 `SKILL.md`、`agents/`、`references/`、`assets/`。

## 使用示例

中文直接说就行：

```text
用 $project-resume-writer。项目路径是 ./my-agent-app，目标岗位是 AI Agent 工程师，帮我写一段能直接放进简历的项目经历。
```

```text
用 $project-resume-writer。这是我的实习项目目录和工作记录，先判断哪些点值得写进后端开发简历，再给我稳重版和工程表达版。
```

英文也可以：

```text
Use $project-resume-writer to turn this project into resume-ready Chinese project experience.
```

## 输出格式

根据你的意图选一种。

### 直接投递版

你只想拿一个能直接贴进简历的版本时：

- 项目名称、技术栈、一句话概述
- 2-4 条简历 bullet
- 需确认 / 可量化补充
- 表达风险提醒

### 完整分析版

你想看分析、筛选或多版本改写时：

- 项目简历价值判断表格
- 不建议重点写的内容
- 需要你确认的信息
- 目标岗位方向
- 项目名称建议
- 稳重正式版 + 工程表达版
- 可补充量化数据的位置
- 表达风险提醒

## 仓库结构

```text
project-resume-writer/
|-- SKILL.md
|-- README.md
|-- agents/
|   `-- openai.yaml
|-- assets/
|   `-- project-resume-writer-title.svg
|-- references/
|   |-- project-resume-guide.md
|   |-- project_signal_patterns.md
|   |-- resume_bullet_patterns.md
|   |-- resume_quantification_rules.md
|   |-- resume_quality_rules.md
|   |-- resume_risk_rules.md
|   |-- resume_style_rules.md
|   |-- role_focus_map.md
|   `-- weak_vs_strong_bullets.md
|-- .github/
|-- CONTRIBUTING.md
|-- CODE_OF_CONDUCT.md
|-- SECURITY.md
|-- .gitignore
`-- LICENSE
```

## 重要文件

- `SKILL.md`：运行时入口，定义触发场景、核心流程和资源路由。
- `agents/openai.yaml`：Codex/OpenAI UI 展示信息；Claude Code 会忽略它。
- `assets/project-resume-writer-title.svg`：GitHub README 顶部标题图。
- `references/resume_quality_rules.md`：质量判断标准。
- `references/role_focus_map.md`：岗位方向适配规则。
- `references/project_signal_patterns.md`：代码和文档信号识别。
- `references/resume_bullet_patterns.md`：bullet 结构和检查模板。
- `references/resume_quantification_rules.md`：可核证量化、占位符和 AI 估算候选规则。
- `references/weak_vs_strong_bullets.md`：弱句改写示例。
- `references/resume_style_rules.md`：投递稿格式、长度和措辞规则。
- `references/resume_risk_rules.md`：风险检查规则。

## 校验

运行 Codex 官方基础校验：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" .
```

运行增强检查（三平台，依赖 [skill-developer](../skill-developer)）：

```bash
python3 <path-to-skill-developer>/scripts/common/check_skill_structure.py . --platform agent
python3 <path-to-skill-developer>/scripts/common/check_skill_structure.py . --platform claude
python3 <path-to-skill-developer>/scripts/common/check_skill_structure.py . --platform codex
```

> 将 `<path-to-skill-developer>` 替换为 skill-developer 在你机器上的实际路径。

## 使用边界

- 不编造指标、百分比、用户规模或业务收益。
- 不泄露内部域名、token、账号、客户名或未公开项目代号。
- 缺少证据时使用待确认表达 `[待补充具体数据]`。
- 不把普通 CRUD 包装成复杂系统设计。
- 不把第三方 API 简单调用写成算法或 Agent 能力。

## License

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE)。
