# Academic Master 3.0

**把课程材料变成可理解、可练习、可复测的备考体系。**

[English](README_EN.md) · [Skill 定义](SKILL.md) · [反馈与建议](https://github.com/2005wzz/academic-master/issues/new/choose) · [参与贡献](CONTRIBUTING.md) · [更新记录](CHANGELOG.md) · [MIT License](LICENSE)

**版本：3.0.0 · 指令型 Skill · MIT 开源**

Academic Master 是一个面向 ChatGPT、Codex 及兼容 Agent Skills 工作流的指令型学习 Skill。它将教材、课件、老师划重点、课堂录音转写、题库和错题整理成适合考试的复习资料，再根据实际答题表现调整训练方式。

它不是普通的知识摘要，也不是独立运行的应用：它是供 AI 助手读取的复用工作流，在可用工具与用户提供的材料范围内辅助学习。

## 核心功能

- **提炼重点**：以真实课程范围和教师要求为依据，区分必学内容、易错点、补充知识，避免把推测当成考试概率。
- **学科自适应**：根据题型和考核能力选用记忆、推导、图像判读、案例、编程等复习方法，而不是让所有学科统一背诵。
- **体系化讲解**：从概念、机制和条件出发，构建知识框架、对照表、答题模板及必要的图示。
- **主动回忆**：根据考试形式设计自测题、变式训练、病例或论述题；先独立作答，再查看反馈。
- **错题强化**：分析错因、纠正理解、安排针对性新题，并根据真实作答更新掌握情况。
- **资料校验**：指出转写疑点、来源冲突、推断与局限，区分课堂考试口径与严谨表述。

## 适用课程

| 模块 | 课程示例 | 侧重点 |
| --- | --- | --- |
| 医学与生命科学 | 内外科学、影像学、生理学、病理学 | 机制、病历、鉴别诊断、图像判读 |
| 理工科 | 高等数学、物理、化学、工程 | 公式条件、推导、计算、证明、变式 |
| 统计与编程 | 流行病学、生物统计、R、Stata | 方法选择、数据分析、代码与结果解释 |
| 人文与法律 | 历史、哲学、政治、法学 | 概念、证据、文本分析与论证 |
| 经管与商科 | 经济学、会计学、管理学 | 指标、模型、业务案例、计算 |
| 语言与技能 | 英语、日语、实践课程 | 语境、表达、纠错、迁移任务 |

交叉课程可组合使用不同模块。例如，卫生统计学同时采用统计方法选择、数学计算及医学情境解释。

## 复习闭环

```mermaid
flowchart TD
    A[提供材料与考试要求] --> B[识别学科与考核能力]
    B --> C[校对材料并排序考点]
    C --> D[生成可学的复习资料]
    D --> E[独立自测]
    E --> F[根据作答定位错因]
    F --> G[重建理解与针对性变式]
    G --> H[独立复测]
    H --> I[更新掌握状态]
    I -->|仍有薄弱点| F
    I -->|阶段性掌握| J[间隔复习与混合练习]
```

## 安装与使用

### Codex 本地使用

本仓库的根目录就是一个完整的 Skill。首先检查 [SKILL.md](SKILL.md) 和参考文档，然后将仓库放在 Codex 可发现的目录中。以下命令适用于安装了 Git 的终端：

**Windows PowerShell**

```powershell
$dest = Join-Path $HOME ".agents/skills/academic-master"
git clone https://github.com/2005wzz/academic-master.git $dest
```

**macOS / Linux**

```bash
git clone https://github.com/2005wzz/academic-master.git "$HOME/.agents/skills/academic-master"
```

如果目标目录已有同名 Skill，请先检查现有内容，不要覆盖。也可将本仓库放在项目的 `.agents/skills/academic-master` 下，供该项目使用。

在支持 Skill 调用的 Codex 环境中：

```text
使用 $academic-master，根据我提供的课件和老师的考试要求，
生成一份高效复习资料，并开始薄弱点诊断。
```

### ChatGPT / 其他兼容平台

如平台支持自定义 Skill，可使用其安装或导入流程，将本仓库作为一个完整的 Skill 目录导入；保留 `SKILL.md` 和 `references/` 的相对位置。安装后在支持的界面选择或提及该 Skill，例如 `@academic-master`。

GitHub 仓库本身不是 ChatGPT 插件商店条目，不保证所有客户端均支持直接导入。不同产品的分发与调用方式可能不同，参见 [官方 Skills 指南](https://learn.chatgpt.com/docs/build-skills)。

如果平台不支持安装 Skill，可将 `SKILL.md` 与所需的参考文件作为对话材料，明确要求助手遵循其复习流程；此方式不等同于已安装系统级 Skill。

### 示例

- [医学：影像期末复习与错题强化](examples/medical.md)
- [理工科：高数期末冲刺与变式训练](examples/stem.md)

## 项目结构

```text
academic-master/
├── SKILL.md                       # 核心工作流与触发条件
├── agents/openai.yaml              # 可选的界面元数据
├── references/
│   ├── discipline-engines.md       # 学科适配模块
│   └── adaptive-practice.md        # 自测、错因与复测闭环
├── examples/
│   ├── medical.md
│   └── stem.md
├── README.md
├── README_EN.md
├── CHANGELOG.md
└── LICENSE
```

## 使用边界

- Skill 不包含题库、教材、个人学习记录、医疗资料、外部 API 密钥或付费服务依赖。
- 考点优先级取决于用户提供的考试范围和真实材料，不能保证押中题目。
- 个性化弱点分析需要真实的答题反馈；跨会话记录与交互控件取决于所用平台和明确授权。
- 当前版本以中文指令为主，可按用户要求用其他语言输出。医学、法律等知识仅用于学习，实际专业决策须依据适用规范与专业意见。

## 反馈与贡献

- [报告问题 / 学习反馈](https://github.com/2005wzz/academic-master/issues/new?template=skill_feedback.md)：说明你的使用场景、实际结果、期望效果与可复现步骤。
- [提出新功能](https://github.com/2005wzz/academic-master/issues/new?template=feature_request.md)：建议新的学科模块、题型或复习方式。
- [查看已有反馈](https://github.com/2005wzz/academic-master/issues)：先查看是否已有相同问题，方便集中讨论。
- [贡献指南](CONTRIBUTING.md)：了解如何修改 Skill、测试流程与提交 Pull Request。

请使用匿名化或自行构造的示例，不要上传个人学习记录、未授权考试材料、真实患者信息或密钥。

## 开源协议

本项目使用 [MIT License](LICENSE)。
