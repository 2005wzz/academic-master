# Academic Master 3.0

**Turn course materials into a structured, testable, adaptive study workflow.**

[简体中文](README.md) · [Skill definition](SKILL.md) · [Feedback](https://github.com/2005wzz/academic-master/issues/new/choose) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [MIT License](LICENSE)

**Version 3.0.0 · Instruction-based skill · MIT licensed**

Academic Master is an instruction-based study skill for agents that support the Agent Skills format. It helps turn textbooks, lecture slides, transcripts, exam requirements and mistakes into study guides and targeted practice. It is not a standalone application.

## Features

- Extract high-priority topics from actual course materials; flag unsupported predictions.
- Choose study methods according to what an exam tests.
- Build knowledge maps, explanations, comparison tables and answer frameworks.
- Generate active-recall questions, worked examples and transfer exercises.
- Diagnose observed mistakes, repair misconceptions and retest with new problems.
- Track learning evidence only when actual answers or authorized records are available.

## Subject modules

| Module | Example courses | Study approach |
| --- | --- | --- |
| Medicine & life sciences | Radiology, pathology, physiology, clinical medicine | Mechanisms, image interpretation, differential diagnosis, cases |
| STEM | Mathematics, physics, chemistry, engineering | Formula assumptions, proofs, calculations, transfer problems |
| Data & computing | Epidemiology, biostatistics, R, Stata, programming | Method selection, code and result interpretation |
| Humanities & law | History, philosophy, social science, law | Evidence, concepts, argumentation, case reasoning |
| Business | Economics, accounting, management | Models, indicators, calculations and business cases |
| Language & skills | English, Japanese, practical courses | Vocabulary, expression, feedback and independent tasks |

Combine modules for interdisciplinary courses.

## Study loop

Course materials → exam scope and priorities → study guide → independent practice → mistake diagnosis → targeted remediation → transfer testing → updated mastery evidence.

## Installation

The repository root contains the skill. Review [SKILL.md](SKILL.md) and its reference files before installing.

For local Codex, clone this repository into a skill discovery directory:

**Windows PowerShell**

```powershell
$dest = Join-Path $HOME ".agents/skills/academic-master"
git clone https://github.com/2005wzz/academic-master.git $dest
```

**macOS / Linux**

```bash
git clone https://github.com/2005wzz/academic-master.git "$HOME/.agents/skills/academic-master"
```

Alternatively, use `.agents/skills/academic-master` inside your project. If a skill with the same name already exists, inspect it first instead of overwriting it.

Example prompt:

```text
Use $academic-master to turn these lecture materials and exam requirements
into a study guide. Explain key concepts and then test my weak points in English.
```

On ChatGPT or another compatible host, use that host's skill installation/import workflow where available, keeping the complete skill directory and its references together. Then mention the installed skill explicitly (e.g. `@academic-master` in a supported ChatGPT skill picker). A GitHub repository is not itself a published ChatGPT plugin, and import availability varies. See the [official Skills guide](https://learn.chatgpt.com/docs/build-skills).

If your host does not install skills, provide the instruction and reference files as conversation materials and ask the agent to follow them. This does not install a persistent skill.

## Examples

- [Medical imaging exam review and mistake remediation](examples/medical.md) (Chinese)
- [Calculus exam review and transfer practice](examples/stem.md) (Chinese)

## Limitations

The core instructions are currently written in Chinese, but the skill can request English or other output languages. It has no bundled question bank, scripts, credentials or personal learner records. It cannot guarantee exam outcomes or maintain progress across sessions unless the host supports accessible records and the learner authorizes their use. Interactive formats depend on the host. This project is for educational use; it is not a substitute for qualified professional advice.

## Feedback & contributing

- [Report a learning issue](https://github.com/2005wzz/academic-master/issues/new?template=skill_feedback.md): include reproducible prompts, expected and actual behavior.
- [Request a feature](https://github.com/2005wzz/academic-master/issues/new?template=feature_request.md): propose a new subject module, question type or learning workflow.
- [Browse existing issues](https://github.com/2005wzz/academic-master/issues) before opening a duplicate.
- Read the [contribution guide](CONTRIBUTING.md) for scope, testing and pull-request guidance.

Use synthetic or authorized examples. Do not disclose personal study records, unauthorized exam content, real patient information or credentials.

## License

[MIT](LICENSE).
