<p align="center">
  <img src="./assets/readme/project-resume/wordmark.webp" alt="Project Resume animated wordmark" width="720" />
</p>

# Project Resume Writer

<p align="center">
  Turn project code, technical documents, and real work notes into concise, evidence-backed Chinese resume experience.
</p>

English | [简体中文](./README-CN.md)

Project Resume Writer is an Agent Skill for Codex, Claude Code, and compatible Agent Skills clients. It first decides what is worth writing, then tailors the evidence to a target role and lets the user choose between a copy-ready resume entry and a detailed project-highlight material library.

It is intentionally not a README-to-resume rewriter. Repository descriptions are treated as background evidence, not personal contribution, and unsupported ownership, metrics, production status, or business impact are never promoted to facts. The runtime workflow and output contract live in [SKILL.md](./SKILL.md).

## Why use it

- **Evidence before wording:** inspect code, design docs, APIs, configuration, tests, and user-provided work notes before drafting.
- **Choose the deliverable first:** separate concise resume wording from a full technical highlight library instead of forcing both purposes into one output.
- **Scale-aware item counts:** inspect modules, workflows, integrations, and engineering mechanisms before recommending a sensible number of bullets or highlights.
- **Role-aware selection:** emphasize different signals for backend, AI Agent, cloud-native, platform, algorithm, data, frontend, full-stack, DevOps/SRE, test, and product roles.
- **Contribution boundaries:** separate project capability from confirmed personal ownership and flag anything that still needs user confirmation.
- **Defensible quantification:** distinguish confirmed metrics, code-verifiable scope, AI estimate candidates, and unknown values.
- **Purpose-shaped output:** keep direct resume bullets concise, while the library mode expands mechanisms, value, code evidence, candidate wording, and interview topics.
- **Risk-aware review:** catch exaggerated verbs, fabricated metrics, weak bullets, sensitive information, and ordinary API integration presented as proprietary AI work.

## Compatibility

| Client | Typical install location | Invocation |
| --- | --- | --- |
| Agent Skills-compatible clients | The client’s configured Skills directory | Automatic matching through the Skill `description` |
| Codex | `${CODEX_HOME:-$HOME/.codex}/skills/project-resume-writer` | `$project-resume-writer` |
| Claude Code | `~/.claude/skills/project-resume-writer` or `.claude/skills/project-resume-writer` | `/project-resume-writer` or automatic matching |

The repository is an instruction-and-reference package. It does not run a service or require a package runtime. The host agent only needs permission to read the project materials you choose to provide.

## Installation

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/oxygen914/project-resume-writer.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/project-resume-writer"
```

### Claude Code

Install for the current user:

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/oxygen914/project-resume-writer.git \
  "$HOME/.claude/skills/project-resume-writer"
```

Or install inside one project:

```bash
mkdir -p .claude/skills
git clone https://github.com/oxygen914/project-resume-writer.git \
  .claude/skills/project-resume-writer
```

After installation, refresh or restart the client so it can rediscover the Skill metadata.

## Quick start

Give the Skill a project path and a target role:

```text
Use $project-resume-writer.
The project is at ./my-agent-app.
Target role: AI Agent engineer.
Use direct-resume mode and write 4 bullets.
```

To build a full project material library:

```text
Use $project-resume-writer to analyze this repository for an AI application role.
Use project-highlight library mode. Inspect the project scale and recommend a count.
Focus on Agent, RAG, Skill, sandbox, memory, integrations, and engineering governance.
```

If mode or count is missing, the Skill performs a lightweight scale scan and asks a combined question such as:

```text
Would you like ① a direct resume project entry or ② a project-highlight material library?
This appears to be a large project, so I recommend about 4–6 items for the former
or 15–20 for the latter. Roughly how many would you like?
```

If the target role is also missing, the Skill combines role, output mode, and item count into one short question. The user may instead say “decide from project scale” and let the Agent continue with its recommendation.

## How it works

1. **Resolve role, mode, and count.** If information is missing, perform a lightweight scale scan and present one combined recommendation.
2. **Read evidence progressively.** The Skill always loads quality, risk, and output-mode rules, then routes to code-analysis, role, direct-resume, highlight-library, quantification, or rewrite references as needed.
3. **Inspect project materials.** It prioritizes entry points, interfaces, configuration, tests, deployment files, architecture documents, and user work notes over broad marketing copy.
4. **Build an evidence ledger.** Each candidate records its mechanism, role value, implementation evidence, ownership, completion state, and wording risk.
5. **Select distinct signals.** Duplicate descriptions of the same mechanism are merged; a topic is split only when its problem, implementation, and interview path are independently meaningful.
6. **Classify numbers.** Metrics are tagged as confirmed, code-verifiable, estimated, or unknown before they can influence the draft.
7. **Draft and review by mode.** Direct mode controls length; library mode expands the evidence, while both enforce item count, attribution, privacy, and overclaiming rules.

```text
Project code + docs + work notes
             │
             ▼
       Scale, mode, and count
             │
             ▼
   Evidence and ownership ledger
             │
             ▼
     Role-focused signal ranking
             │
             ▼
 Direct resume / highlight library
```

## Common workflows

### Generate from a repository

```text
Analyze ./sandbox-server for a cloud-native engineering role.
Use direct-resume mode and write 4 bullets. Use code and tests as evidence,
and mark any ownership claim that I still need to confirm.
```

### Build a project-highlight material library

```text
Analyze ./kubeoncall for an AI Agent engineering role.
Use project-highlight library mode and write 15–20 items.
For each item, expand the mechanism, engineering value, code evidence,
candidate resume wording, and interview discussion points.
```

### Rewrite existing bullets

```text
Rewrite these project bullets for a backend role.
Keep every factual boundary, remove buzzwords, and explain which claims are too weak or too strong.
```

### Add defensible metrics

```text
Find code-verifiable or documented metrics in this project.
Keep unverified estimates outside the direct-application version.
```

### Compare two resume styles

```text
Produce a conservative formal version and a more engineering-focused version.
Keep both versions interview-defensible.
```

## Output modes

| Mode | Best for | Main contents |
| --- | --- | --- |
| Direct resume project entry | A copy-ready entry or a candidate bullet pool is needed | Project heading, one-sentence summary, usually 2–6 bullets, confirmation items, risk reminder |
| Project-highlight material library | The user wants full technical coverage for later selection or interview preparation | Usually 6–30 numbered highlights; each expands value, mechanism, evidence, candidate wording, interview angles, and necessary boundaries |

The user controls the count. When no count is given, the Skill recommends one from the number of independently defensible capability groups rather than raw files or lines of code. Small projects usually warrant 2–3 direct bullets or 6–10 library items; large projects usually warrant 4–6 direct bullets or 15–20 library items; multi-system libraries may reach 20–30.

“Full analysis” is an optional depth wrapper rather than a third deliverable. It can add value assessment, rejected material, evidence sources, quantification opportunities, and risks around either mode. If both deliverables are requested, the Skill builds the library first and then compresses its strongest material into the direct resume entry.

## Evidence and quantification

| Evidence level | Typical source | May enter the direct resume? |
| --- | --- | --- |
| Confirmed | User statement, monitoring, benchmark, report, test result, or formal document | Yes |
| Code-verifiable | Stable counts of APIs, commands, modules, protocols, tests, or supported scenarios | Yes, when presented as project scope rather than business impact |
| Estimated | AI-generated point value or range based on assumptions | No; keep it in a clearly marked review worksheet |
| Unknown | No reliable source | No; omit it or use `[待补充具体数据]` |

One meaningful, reproducible number is preferred over several vanity counts. Lines of code, dependency totals, commit counts, and repository size are not treated as impact metrics.

## Role focus

The bundled [role focus map](./references/role_focus_map.md) covers:

- backend engineering;
- AI Agent engineering;
- cloud-native and FaaS engineering;
- platform engineering;
- algorithm and data engineering;
- frontend and full-stack engineering;
- DevOps/SRE and test development;
- product management;
- user-defined directions.

The role map changes what the Skill selects and emphasizes; it does not change project facts.

## Safety and limitations

- Code can prove that a capability exists, but it cannot prove who designed or implemented it. Provide your actual contribution scope for stronger wording.
- A README alone is not sufficient evidence for personal contribution. The Skill prefers implementation, configuration, tests, and user work notes.
- Claims such as “led,” “built from zero,” “productionized,” “served millions,” or “improved by X%” require explicit evidence.
- AI-estimated metrics are brainstorming aids and must remain outside the direct resume until the user verifies them against real records.
- Third-party API calls are not described as self-developed algorithms or Agent capabilities.
- Private URLs, credentials, customer names, unreleased project names, personal documents, and unnecessary internal architecture details must be redacted.
- Generated wording still needs a final human review for accuracy, ownership, confidentiality, and current resume context.

See [resume risk rules](./references/resume_risk_rules.md) and the repository [security policy](./SECURITY.md) for the full boundary.

## Repository map

```text
project-resume-writer/
├── SKILL.md                         Runtime workflow and resource routing
├── agents/openai.yaml               Client-facing metadata
├── references/
│   ├── output_mode_rules.md         Mode, scale, and item-count decisions
│   ├── highlight_library_format.md  Detailed highlight-library contract
│   ├── project_signal_patterns.md   Evidence discovery and labels
│   ├── role_focus_map.md            Role-specific emphasis
│   ├── resume_bullet_patterns.md    Reusable bullet structures
│   ├── resume_quality_rules.md      Quality and scoring rules
│   ├── resume_quantification_rules.md
│   ├── resume_risk_rules.md
│   ├── resume_style_rules.md
│   └── weak_vs_strong_bullets.md    Rewrite examples
└── assets/readme/project-resume/    SVG, Lottie, and animated WebP hero
```

`SKILL.md` is the runtime source of truth. Detailed examples and role-specific guidance stay in `references/` so the core instruction remains focused.

## Troubleshooting

### The Skill does not trigger

Confirm that the directory name is `project-resume-writer`, `SKILL.md` is directly inside it, and the client was refreshed after installation. You can also invoke it explicitly with `$project-resume-writer` in Codex or `/project-resume-writer` in Claude Code.

### It asks for a role, mode, and item count

That is expected behavior. The role controls evidence selection, the mode decides between concise application wording and full material capture, and the count should match the project's credible signal density. Say “recommend from project scale and continue” if you want the Agent to choose.

### The output uses cautious ownership language

Repository evidence may show the implementation but not your personal scope. Add what you designed, implemented, tested, operated, or optimized, and identify any work shared with a team.

### The output has no performance percentage

No verified metric was found. Provide a benchmark, monitoring result, test report, or user-confirmed value; otherwise keep a placeholder or a non-numeric observable result.

## Validation

If Codex’s bundled Skill validator is available:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" .
```

For optional Agent Skills, Claude Code, and Codex structure checks, place [skill-developer](https://github.com/oxygen914/skill-developer) beside this repository and run:

```bash
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform agent
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform claude
python3 ../skill-developer/scripts/common/check_skill_structure.py . --platform codex
```

## Contributing

Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request. Good first contributions include realistic weak-versus-strong examples, clearer role focus rules, safer evidence boundaries, and improvements to final resume polish.

Please follow the [Code of Conduct](./CODE_OF_CONDUCT.md). Report privacy or security concerns through the process in [SECURITY.md](./SECURITY.md), without including private resumes, project code, credentials, or internal URLs in a public issue.

## License

Project Resume Writer is released under the [MIT License](./LICENSE).
