<p align="center">
  <img src="./assets/readme/project-resume/wordmark.webp" alt="Project Resume 动态标题" width="720" />
</p>

# Project Resume Writer

<p align="center">
  从项目代码、技术文档和真实工作记录中，提炼可信、克制、可经受面试追问的中文简历项目经历。
</p>

[English](./README.md) | 简体中文

Project Resume Writer 是一个兼容 Codex、Claude Code 和 Agent Skills 客户端的 Agent Skill。它先判断哪些材料值得写，再根据目标岗位筛选证据，并让用户选择生成“可直接投递的简历项目写法”或“不受简历篇幅限制的项目亮点素材库”。

它不是“把 README 换个说法塞进简历”的改写器。项目介绍只作为背景证据，不自动等同于个人贡献；没有证据支持的归属、指标、上线状态和业务收益也不会被包装成事实。运行时流程与输出边界以 [SKILL.md](./SKILL.md) 为准。

## 为什么使用它

- **先核验证据，再组织语言：** 写作前检查代码、设计文档、接口、配置、测试和用户提供的工作记录。
- **先选择交付物：** 区分直接简历稿与详细亮点素材库，避免把“可投递篇幅”和“完整技术价值”混在同一份输出里。
- **按规模推荐条数：** 先轻量查看模块、工作流、集成和工程机制，再建议直接简历 bullet 或素材库亮点的合理数量。
- **按岗位筛选素材：** 面向后端、AI Agent、云原生、平台、算法、数据、前端、全栈、DevOps/SRE、测试和产品岗位调整表达重点。
- **明确贡献边界：** 区分项目已有能力与已确认的个人贡献，对仍需确认的归属单独标注。
- **量化结果可追溯：** 区分已确认指标、代码可核证范围、AI 估算候选和未知数据。
- **输出适配实际用途：** 直接模式生成聚焦 bullet；素材库模式逐项展开机制、价值、代码证据、候选表达和面试话题。
- **主动控制表达风险：** 识别夸大动词、虚构指标、弱句、敏感信息，以及把普通接口调用包装成自研 AI 能力的问题。

## 兼容性

| 客户端 | 常见安装位置 | 调用方式 |
| --- | --- | --- |
| 兼容 Agent Skills 的客户端 | 客户端配置的 Skills 目录 | 根据 Skill `description` 自动匹配 |
| Codex | `${CODEX_HOME:-$HOME/.codex}/skills/project-resume-writer` | `$project-resume-writer` |
| Claude Code | `~/.claude/skills/project-resume-writer` 或 `.claude/skills/project-resume-writer` | `/project-resume-writer` 或自动触发 |

本仓库只包含指令和参考规则，不运行服务，也没有额外的软件包运行时依赖。宿主 Agent 只需要有权限读取你主动提供的项目材料。

## 安装

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/oxygen914/project-resume-writer.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/project-resume-writer"
```

### Claude Code

安装到当前用户：

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/oxygen914/project-resume-writer.git \
  "$HOME/.claude/skills/project-resume-writer"
```

或安装到单个项目：

```bash
mkdir -p .claude/skills
git clone https://github.com/oxygen914/project-resume-writer.git \
  .claude/skills/project-resume-writer
```

安装完成后，刷新或重启客户端，让它重新发现 Skill metadata。

## 快速开始

提供项目路径和目标岗位：

```text
使用 $project-resume-writer。
项目路径是 ./my-agent-app。
目标岗位是 AI Agent 工程师。
选择直接简历项目写法，写 4 条。
```

如果希望完整沉淀项目素材：

```text
使用 $project-resume-writer 分析这个仓库，目标岗位是 AI 应用开发。
选择项目亮点素材库模式。先判断项目规模并推荐条目数，
重点展开 Agent、RAG、Skill、Sandbox、记忆、系统集成和工程治理。
```

如果没有指定模式或条数，Skill 会先轻量查看项目规模，然后给出类似这样的建议：

```text
你希望输出 ① 直接简历项目写法，还是 ② 项目亮点素材库？
初步判断这是大型项目，建议前者约 4–6 条、后者约 15–20 条；你希望大概写多少条？
```

如果目标岗位也未说明，Skill 会把岗位、输出模式和条目数量合并成一次简短询问。用户也可以直接说“按项目规模决定”，让 Agent 采用推荐值继续生成。

## 工作原理

1. **确认岗位、模式与条数。** 若信息不完整，先轻量判断规模，再一次性给出选择和推荐值。
2. **渐进读取证据规则。** 每次必读质量、风险和模式规则，再按场景加载代码分析、岗位、直接简历、素材库、量化或弱句改写参考。
3. **检查项目材料。** 优先读取入口、接口、配置、测试、部署文件、架构文档和用户工作记录，不依赖宽泛宣传文案。
4. **建立证据台账。** 为候选点记录技术机制、岗位价值、实现证据、个人归属、完成状态和表达风险。
5. **筛选独立信号。** 合并同一机制的重复描述，只在问题、实现和面试展开均独立时拆分条目。
6. **给数字分级。** 在写入简历前，将指标归类为已确认、代码可核证、AI 估算或未知。
7. **按模式生成并复核。** 直接模式控制篇幅；素材库模式充分展开，并检查条目数量、证据、归因、隐私和夸大风险。

```text
项目代码 + 文档 + 工作记录
             │
             ▼
      规模、模式与条数
             │
             ▼
       证据与归属台账
             │
             ▼
       按岗位筛选信号
             │
             ▼
   直接简历稿 / 项目亮点素材库
```

## 常用场景

### 从项目仓库生成经历

```text
分析 ./sandbox-server，目标岗位是云原生工程师。
使用直接简历模式，写 4 条；以代码和测试为证据，
无法确认属于我个人的工作请单独标注。
```

### 建立项目亮点素材库

```text
分析 ./kubeoncall，目标岗位是 AI Agent 工程师。
使用项目亮点素材库模式，写 15–20 条。
每条展开技术机制、工程价值、代码证据、候选简历表达和面试话题。
```

### 改写已有简历 bullet

```text
把这些项目 bullet 改成后端岗位版本。
保留事实边界，删除空泛词，并说明哪些表达太弱或太强。
```

### 补充可核证量化

```text
从这个项目里寻找代码可核证或文档已确认的指标。
未核验的估算值不要进入可直接投递版本。
```

### 对比两种表达风格

```text
生成一版稳重正式表达和一版更偏工程表达。
两版都必须能经得住面试追问。
```

## 输出模式

| 模式 | 适用场景 | 主要内容 |
| --- | --- | --- |
| 直接简历项目写法 | 需要立即复制到简历，或建立候选 bullet 池 | 项目标题、一句话概述、通常 2–6 条 bullet、待确认项、风险提醒 |
| 项目亮点素材库 | 需要完整罗列技术价值、后续按岗位筛选或准备面试 | 通常 6–30 条编号亮点；每条包含价值、详细机制、技术拆解、代码证据、候选表达、面试展开和必要边界 |

具体条数由用户决定；未指定时按项目中可独立支撑的能力组推荐，而不是按文件数或代码行数判断。小型项目通常建议直接稿 2–3 条、素材库 6–10 条；大型项目通常建议直接稿 4–6 条、素材库 15–20 条；多系统项目的素材库可扩展到 20–30 条。

“完整分析版”不再作为第三种交付物，而是可叠加在任一模式外的分析深度：它会补充价值判断、不建议素材、证据来源、量化机会和表达风险。用户明确要求两者时，Skill 会先建立素材库，再从中压缩出直接简历稿。

## 证据与量化

| 证据等级 | 常见来源 | 能否进入直接投递版 |
| --- | --- | --- |
| Confirmed | 用户说明、监控、Benchmark、报表、测试结果或正式文档 | 可以 |
| Code-verifiable | 可稳定统计的 API、命令、模块、协议、测试或支持场景 | 可以，但只能表达项目范围，不能冒充业务收益 |
| Estimated | AI 基于假设生成的点值或区间 | 不可以，只能进入带醒目标记的核验工作表 |
| Unknown | 没有可靠来源 | 不可以，应删除数字或保留 `[待补充具体数据]` |

一个有统计口径、可复现的数字，优于多个没有岗位价值的数量。代码行数、依赖数、提交数和仓库体积不会被当作成果指标。

## 岗位适配

内置的 [岗位适配规则](./references/role_focus_map.md) 覆盖：

- 后端工程；
- AI Agent 工程；
- 云原生与 FaaS 工程；
- 平台开发；
- 算法与数据工程；
- 前端与全栈工程；
- DevOps/SRE 与测试开发；
- 产品经理；
- 用户自定义方向。

岗位规则只改变素材选择和强调重点，不会改变项目事实。

## 安全边界与限制

- 代码可以证明某项能力存在，但不能证明由谁设计或实现。补充真实职责范围后，才能使用更明确的贡献表达。
- README 不能单独证明个人贡献；Skill 会优先寻找实现、配置、测试和用户工作记录。
- “主导”“从 0 到 1”“上线生产”“服务百万用户”“提升 X%”等结论必须有明确证据。
- AI 估算只能帮助追问和收集数据；在用户用真实记录确认前，不得进入直接投递版本。
- 普通第三方 API 调用不会被描述成自研算法或 Agent 能力。
- 内部地址、凭证、客户名称、未发布项目名、个人证件及不必要的内部架构细节必须脱敏。
- 最终文案仍需人工确认真实性、贡献归属、保密边界和当前简历上下文。

完整边界见 [简历风险规则](./references/resume_risk_rules.md) 和仓库的 [安全政策](./SECURITY.md)。

## 仓库结构

```text
project-resume-writer/
├── SKILL.md                         运行时流程和资源路由
├── agents/openai.yaml               客户端展示 metadata
├── references/
│   ├── output_mode_rules.md         双模式、规模与条目数决策
│   ├── highlight_library_format.md  详细亮点素材库格式
│   ├── project_signal_patterns.md   证据发现与标签
│   ├── role_focus_map.md            按岗位调整重点
│   ├── resume_bullet_patterns.md    可复用的 bullet 结构
│   ├── resume_quality_rules.md      质量判断与评分
│   ├── resume_quantification_rules.md
│   ├── resume_risk_rules.md
│   ├── resume_style_rules.md
│   └── weak_vs_strong_bullets.md    强弱表达对照
└── assets/readme/project-resume/    SVG、Lottie 与动态 WebP 封面
```

`SKILL.md` 是运行时唯一事实来源。详细示例和岗位规则放在 `references/`，避免核心指令过度膨胀。

## 常见问题

### Skill 没有触发

确认目录名为 `project-resume-writer`，`SKILL.md` 直接位于该目录下，并在安装后刷新客户端。也可以在 Codex 中显式调用 `$project-resume-writer`，或在 Claude Code 中调用 `/project-resume-writer`。

### Skill 为什么询问岗位、模式和条数

这是预期行为。投递方向会影响证据选择，输出模式决定内容是“压缩后可直接投递”还是“完整素材沉淀”，条目数则需要与项目的有效技术信号数量匹配。若不想逐项选择，可以直接说“按项目规模推荐并继续”。

### 输出使用了较保守的贡献动词

仓库只能证明实现存在，不能证明你的个人职责。补充你实际设计、开发、测试、运维或优化的内容，并说明哪些工作由团队协作完成。

### 输出里没有性能提升百分比

当前材料中没有找到可核验证据。可以补充 Benchmark、监控、测试报告或经你确认的数据；否则应保留占位符或使用不带数字的可观察结果。

## 验证

如果本地有 Codex 自带的 Skill 校验器：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" .
```

如需执行 Agent Skills、Claude Code 和 Codex 三平台结构检查，可将 [skill-developer](https://github.com/oxygen914/skill-developer) 放在本仓库同级目录，然后运行：

```bash
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform agent
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform claude
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform codex
```

## 参与贡献

提交 PR 前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。适合入门的贡献包括：补充真实的强弱句示例、完善岗位适配规则、收紧证据边界，以及改进最终投递稿的语言质量。

参与讨论时请遵守 [行为准则](./CODE_OF_CONDUCT.md)。隐私或安全问题请按照 [SECURITY.md](./SECURITY.md) 说明反馈，不要在公开 Issue 中附带私人简历、项目代码、凭证或内部地址。

## License

Project Resume Writer 使用 [MIT License](./LICENSE)。
