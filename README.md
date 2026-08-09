# Text Visual Translator / 文字视觉转译器

> 文字负责说出含义，图像负责留下感受。

一个面向中文社交媒体的 Agent Skill：把主题或现成文案转译成具有语义配图的编辑式文字卡，并生成抖音、小红书可直接复制的发布内容。

它不是“把字放进模板”，而是先理解文案中的张力，再选择一个能增加第二层含义的视觉母题。

## 它能完成什么

```text
选题研究 → 原创或微调文案 → 视觉母题 → 图像生成 → 精确核字 → 平台内容
```

- 从职场、关系、家庭与成长等中文社交议题中提炼高共鸣选题
- 锁定原文、轻微润色或根据主题原创短文案
- 选择图文关系、视觉风格、画幅与前后景层级
- 生成克制、有编辑出版感的 3:4 或 9:16 文字卡
- 逐字核对中文、标点、断行和强调位置
- 输出抖音与小红书标题、正文和 hashtag

## 视觉原则

- 一张图只表达一个核心观点，使用一个主要视觉母题。
- 文字始终是第一视觉中心；配图负责情绪、隐喻或叙事。
- **承载核心文字与主要信息的主卡必须使用浅色系。** 外部背景可以深色或高对比，但不能把主卡反转成深底浅字。
- 保持充足留白、明确层级、成人化表达和统一的系列气质。
- 禁止无关装饰、廉价鸡汤感、伪数据、额外文字、Logo 和水印。

## 案例

### 职场现实 · 降本增效

| 浅灰金属背景 | 深色外景 + 浅色主卡 |
| --- | --- |
| ![降本增效浅灰金属文字卡](outputs/text-visual-translator-cost-efficiency-v1.png) | ![降本增效深色外景浅色主卡](outputs/text-visual-translator-cost-efficiency-v2.png) |

将“减少油耗却要行驶更远”转译成下坡、汽车和低油量表，以 `literalized_metaphor` 承接职场讽刺。

### 工作与生活 · 失衡结构

<img src="outputs/text-card-work-life-balance-mobile.png" alt="工作与生活失衡文字卡" width="460">

用不对称天平表现“工作不断加码，生活负责配重”，让关系结构本身完成表达。

### 情绪劳动 · 雨夜信笺

<img src="outputs/text-card-emotional-stability-letter.png" alt="情绪稳定雨夜信笺文字卡" width="520">

深色雨夜只作为外部氛围，核心文字仍落在浅色信笺主卡上；声波与静音符号形成第二层语义。

## 快速使用

```text
用文字视觉转译器研究一个近期职场话题，原创文案并直接出图，再给我抖音和小红书发布内容。
```

```text
这段文案允许轻微调整语序。做成 3:4 克制的社交文字卡，图片必须与主题高度相关。
```

```text
围绕婚姻中的隐形劳动给我三个选题，先不要生成。
```

更多调用方式见 [examples.md](text-visual-translator/examples.md)。

## 安装

复制 `text-visual-translator/` 到兼容的 Skills 目录：

```bash
cp -R text-visual-translator ~/.codex/skills/
```

也可以将其放入项目级 `.agents/skills/`，或其他兼容 Agent Skills 的目录。

## 项目结构

```text
.
├── README.md
├── LICENSE
├── outputs/                         # 案例图片
└── text-visual-translator/
    ├── SKILL.md                     # 核心工作流
    ├── examples.md                  # 调用示例
    ├── agents/openai.yaml           # Skill UI 元数据
    └── references/                  # 按需加载的专项规范
```

## 设计边界

Skill 优化高共鸣、高讨论度内容，但不依赖性别对立、伪心理学、创伤营销或未经核实的热点标签。涉及趋势、事件和当前 hashtag 时，必须先联网核实。

## License

[MIT](LICENSE)
