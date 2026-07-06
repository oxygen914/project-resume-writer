# Project Resume Writer

Project Resume Writer is a Codex skill for turning project code, documentation, and work notes into resume-ready Chinese project experience. It focuses on evidence-based resume writing: first identify what is worth writing, then tailor the wording to a target role, and finally produce concise, defensible resume bullets.

This skill is designed for candidates who want to describe software projects, internships, research projects, open-source work, platform engineering, AI Agent work, backend systems, data pipelines, frontend engineering, DevOps/SRE work, testing infrastructure, or product-facing projects in a more structured and interview-ready way.

## What It Does

- Reads project directories, README files, docs, configs, tests, and implementation traces.
- Extracts role-relevant resume signals from code and project material.
- Separates strong resume material from weak or risky claims.
- Produces Chinese resume project entries in direct resume format or full analysis format.
- Avoids fabricated metrics, README-style summaries, vague buzzwords, and unsupported ownership claims.
- Adds risk reminders for missing contribution boundaries, metrics, production scope, and confidentiality issues.

## Why This Skill Exists

Many project descriptions fail because they either repeat the README or inflate ordinary implementation work into unsupported claims. This skill is opinionated in the other direction: it prefers specific, cautious, and interview-defensible writing.

Good output should answer questions such as:

- What did this person actually build?
- Which module, mechanism, or engineering problem is being described?
- Why is this point relevant to the target role?
- What evidence supports the claim?
- What still needs the user's confirmation?

## Directory Structure

```text
project-resume-writer/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── config.yml
│   │   └── feature_request.md
│   └── pull_request_template.md
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── project-resume-guide.md
│   ├── project_signal_patterns.md
│   ├── resume_bullet_patterns.md
│   ├── resume_quality_rules.md
│   ├── resume_risk_rules.md
│   ├── resume_style_rules.md
│   ├── role_focus_map.md
│   └── weak_vs_strong_bullets.md
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── .gitignore
└── LICENSE
```

## Installation

Copy this folder into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R project-resume-writer "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Restart Codex or reload skills if your environment requires it.

## Usage

Invoke the skill by name:

```text
Use $project-resume-writer to turn this project into resume-ready Chinese project experience.
```

Typical prompts:

```text
Use $project-resume-writer. 项目路径是 ./my-agent-app，目标岗位是 AI Agent 工程师，帮我写一段可直接放进简历的项目经历。
```

```text
Use $project-resume-writer. 这是我的实习项目目录和工作记录，请先判断哪些点值得写进后端开发简历，再给我稳重版和工程表达版。
```

```text
Use $project-resume-writer. 我没有明确的个人贡献记录，请基于代码提炼候选素材，并标注哪些地方需要我确认。
```

## Inputs

The skill can work with one or more of the following:

- Project directory or local repository path.
- README, design docs, API docs, architecture docs, or work notes.
- Dependency, build, deployment, CI, or test configuration.
- User-provided contribution notes.
- Target role, such as backend engineer, AI Agent engineer, data engineer, frontend engineer, DevOps/SRE engineer, test development engineer, algorithm engineer, platform engineer, product manager, or a custom direction.

When the target role is missing, the skill asks for it before producing a final resume version.

## Output Modes

### Direct Resume Format

Use this when the user wants a concise entry that can be pasted into a resume:

```markdown
## 项目经历（可直接投递）
**{项目名称}｜{技术栈}｜{角色/时间，如已提供}**
一句话概述：...

- ...
- ...
- ...

## 需确认/可量化补充
- ...

## 表达风险提醒
- ...
```

### Full Analysis Format

Use this when the user wants strict analysis, screening, or multiple writing versions:

- Resume value judgment.
- Recommended and non-recommended points.
- Required confirmations.
- Target-role direction.
- Project name suggestion.
- One-sentence summary.
- Formal and engineering-oriented bullet versions.
- Quantification opportunities.
- Interview follow-up preparation.
- Expression risk reminders.

## Writing Principles

The skill follows these principles:

- Write contribution statements, not project manuals.
- Do not turn README content directly into resume bullets.
- Tie technology stacks to concrete modules, actions, mechanisms, or results.
- Prefer precise small contributions over vague large achievements.
- Use cautious wording when contribution boundaries are unclear.
- Mark missing metrics as `[待补充具体数据]`.
- Avoid unsupported claims such as "主导", "独立负责", "从 0 到 1", "上线生产环境", "显著提升", or "支撑百万级用户".
- Remove sensitive internal names, private URLs, tokens, account names, and customer names.

## Reference Files

- `references/resume_quality_rules.md`: quality criteria for strong technical resume bullets.
- `references/role_focus_map.md`: role-specific emphasis and de-emphasis rules.
- `references/project_signal_patterns.md`: code and documentation signals worth inspecting.
- `references/resume_bullet_patterns.md`: reusable bullet structures and checks.
- `references/weak_vs_strong_bullets.md`: examples of weak and strong resume wording.
- `references/resume_style_rules.md`: final resume format, length, verbs, and polish rules.
- `references/resume_risk_rules.md`: overclaiming, unsupported metrics, and confidentiality checks.
- `references/project-resume-guide.md`: short navigation guide for the reference files.

## Development

This repository is mostly prompt and reference content. Keep changes concise and evidence-oriented.

Recommended workflow:

1. Update `SKILL.md` only for core workflow or resource routing changes.
2. Put detailed writing rules in `references/`.
3. Keep reference files focused and avoid duplicating the same rule in many places.
4. Validate the skill after changes.

If you have Codex's skill validation script available, run:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py /path/to/project-resume-writer
```

## Contributing

Contributions are welcome. Good contributions usually improve one of these areas:

- Better role-specific resume criteria.
- More realistic weak-vs-strong examples.
- Clearer risk controls for unsupported claims.
- Better evidence tracing from code to resume bullets.
- More concise final resume formatting.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Security and Privacy

Resume writing often involves private code, work history, internal project names, customer names, URLs, tokens, and account details. Do not include sensitive real-world data in issues, examples, or pull requests.

For responsible disclosure guidance, see [SECURITY.md](SECURITY.md).

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.
