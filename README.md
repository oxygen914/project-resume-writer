<p align="center">
  <img src="assets/readme/project-resume/wordmark.gif" alt="Project Resume animated wordmark" width="720" />
</p>

# Project Resume Writer

从项目代码、文档和真实工作记录中提炼中文简历项目经历：先判断什么值得写，再按目标岗位生成克制、可信、经得住追问的技术表达。

它不会把 README 换个说法塞进简历，也不会用虚构指标制造“亮点”。运行时规则与输出边界以 [SKILL.md](SKILL.md) 为准。

## 能做什么

- 从项目目录、代码、设计文档、配置和测试中寻找可核证的简历信号。
- 面向后端、AI Agent、算法、云原生、平台、数据或产品岗位调整表达重点。
- 输出可直接投递的 2–4 条项目 bullet，或完整的价值判断与多版本改写。
- 提取有证据的量化信息，并明确区分事实、代码计数、待确认数据和 AI 估算候选。
- 审核已有简历中的过度归因、虚构指标、弱表达和隐私风险。

## 兼容性

| 平台 | 安装位置 | 调用方式 |
| --- | --- | --- |
| Agent Skills | 客户端约定的 Skills 目录 | 根据 `description` 自动触发 |
| Codex | `${CODEX_HOME:-$HOME/.codex}/skills` | `$project-resume-writer` |
| Claude Code | `~/.claude/skills` 或 `.claude/skills` | `/project-resume-writer` 或自动触发 |

## 安装

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R project-resume-writer "${CODEX_HOME:-$HOME/.codex}/skills/"
```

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

安装后刷新或重启对应客户端，使 Skill metadata 被重新发现。

## 快速开始

提供项目路径和目标岗位即可：

```text
用 $project-resume-writer。项目路径是 ./my-agent-app，目标岗位是 AI Agent 工程师，帮我生成可直接投递的项目经历。
```

需要先筛选素材时：

```text
用 $project-resume-writer 分析这个项目。目标是后端开发岗位，先判断哪些点值得写，再给稳重版和工程表达版。
```

如果没有说明目标岗位，Skill 会先确认方向，再生成最终投递稿。

## 输出内容

### 直接投递版

- 项目名称、技术栈与一句话概述
- 2–4 条简历 bullet
- 需确认或可量化补充
- 表达风险提醒

### 完整分析版

- 项目简历价值判断与证据来源
- 不建议重点写的内容
- 目标岗位适配和需确认信息
- 稳重正式版与工程表达版
- 量化补充位置和风险提醒

## 可信表达边界

- 不编造指标、百分比、用户规模或业务收益。
- 不把普通 CRUD 包装成复杂系统设计。
- 不把第三方 API 调用描述成自研算法或 Agent 能力。
- 无法确认的归属、上线状态和结果使用待确认表达。
- AI 估算只用于讨论和数据收集，不直接进入可投递版本。
- 不泄露内部域名、token、账号、客户名或未公开项目代号。

## 验证

在仓库根目录运行 Codex 基础校验：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" .
```

如本地同时有 [skill-developer](../skill-developer)，可运行三平台增强检查：

```bash
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform agent
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform claude
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform codex
```

## 仓库导航

- [SKILL.md](SKILL.md)：运行时流程、输出格式与资源路由。
- [质量规则](references/resume_quality_rules.md)：高质量 bullet 的判断标准。
- [风险规则](references/resume_risk_rules.md)：指标、归因与隐私边界。
- [岗位适配](references/role_focus_map.md)：不同岗位的表达重点。
- [项目信号](references/project_signal_patterns.md)：从代码与文档识别可写素材。
- [量化规则](references/resume_quantification_rules.md)：可核证数字与待确认数据的处理方式。
- [强弱句对照](references/weak_vs_strong_bullets.md)：常见弱句与改写示例。

## 参与项目

提交改进前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按照 [SECURITY.md](SECURITY.md) 说明反馈。

## License

本项目采用 [MIT License](LICENSE)。
