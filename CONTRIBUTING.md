# 参与贡献 / Contributing

感谢你帮助 Academic Master 改进！你不需要会编程，真实、可复现的学习反馈同样重要。

## 中文

### 提交建议或问题

1. 先阅读 [已有 Issues](https://github.com/2005wzz/academic-master/issues)，避免重复。
2. 在 [反馈入口](https://github.com/2005wzz/academic-master/issues/new/choose) 选择使用反馈或功能建议。
3. 说明课程、考试题型、使用平台、Skill 版本、最小示例，以及实际与期望的结果。对于新的学科模块，请提供一个典型学习任务。
4. 使用匿名化、自编或已经获准分享的材料。不要公开个人答题记录、未授权试题、真实患者资料或密钥。

不需要完整复现才能提出反馈，但能复现的问题往往更容易定位。

### 修改 Skill

- `SKILL.md`：核心流程和触发条件。避免把某一学科的固定输出格式强加给所有课程。
- `references/discipline-engines.md`：学科适配策略。
- `references/adaptive-practice.md`：自测、错因诊断与复测。
- `examples/`：匿名化或构造的提示词示例。
- `README.md`、`README_EN.md`：使用说明；必要时保持两种语言同步。

从 main 创建独立分支，提交最小而明确的变更，再打开 Pull Request 并说明修改动机与验证方法。无需编写程序来验证纯指令型改动。

### 验证建议

- 检查 `SKILL.md` 的 YAML frontmatter 及相对引用是否有效。
- 用与改动相关的真实任务结构或合成提示词进行一次试用，再用不同情境的提示词复测。不要把预期答案直接泄露给被测助手。
- 检查是否存在虚构题库、来源、答案、个人掌握记录或跨平台能力。
- 检查教学内容的准确性，必要时核实权威来源。
- 记录未验证的场景；不要把格式通过当作所有学科的教学质量保证。
- 文档或社区维护方面的改动也请检查链接与模板格式。

### 版本维护

版本采用 `主版本.次版本.修订版本`：架构变更、功能新增、本体修复分别在合适的版本中记录。尚未打包的改动归入 CHANGELOG 的 Unreleased 部分。

## English

Start with an existing issue or open a [feedback or feature request](https://github.com/2005wzz/academic-master/issues/new/choose). Include a reproducible, non-sensitive prompt, context, skill version, expected behavior and actual behavior.

The core workflow is in `SKILL.md`; discipline-specific guidance and adaptive practice are in `references/`. Contribute changes on a separate branch and describe the change, rationale, evidence and remaining limitations in a pull request. Test instruction changes on relevant and unfamiliar scenarios, preserve source accuracy, and avoid claims that a format or an unobserved answer proves learning mastery.

Use synthetic or authorized inputs. Never post private learner records, real patient information, unauthorized exam materials or secrets. Update related usage examples and bilingual documentation when appropriate.
