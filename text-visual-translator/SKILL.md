---
name: text-visual-translator
description: >-
  Turns Chinese-first social topics or supplied copy into high-resonance editorial
  text-card images and platform-ready captions. Researches timely themes when needed,
  selects or lightly edits copy, translates meaning into content-matched imagery,
  generates restrained 3:4 or 9:16 visuals, verifies exact text, and packages posts
  for Xiaohongshu and Douyin. Use for workplace reality, relationships, marriage,
  gendered emotional experience, family of origin, personal growth, loneliness,
  friendship, healing, quote cards, social-media graphic posts, and complete
  topic-to-image-to-caption workflows. Do not use for photo-led memory translation.
---

# Text Visual Translator / 文字视觉转译器

> Core principle: **文字负责说出含义，图像负责留下感受。**

把主题或文案转化为完整社交图文：选题研究、原创或微调文案、语义配图、图像生成、文字核验，以及抖音 / 小红书发布内容。

不要把任务降级为“文字套模板”。先理解文案，再选择一个能增加第二层含义的视觉母题。

## Operating modes

- 用户给出完整文案：默认 `source_mode: user_copy`，只做轻度修正。
- 用户只给主题：默认生成 3–5 个候选，评分后推荐 1 个。
- 用户要求近期热点、热门标签或趋势：先联网研究，并标明推断；不要虚构热度。
- 用户说“直接出图”：选定一个方向并执行，不重复确认。
- 用户说“先给方向 / 不要生成”：最多给 3 个差异明显的方案，不调用生图。
- 用户只要平台文案：不要重新生成图片。

## End-to-end workflow

Copy and track:

```text
- [ ] 1. 读取输入、平台、比例、文案修改权限与交付范围
- [ ] 2. 必要时研究趋势；建立候选选题并评分
- [ ] 3. 锁定最终文案、断行、强调词和语气
- [ ] 4. 提炼核心张力、视觉母题与 IMAGE_RELATION_MODE
- [ ] 5. 选择 STYLE_MODE、前后景关系、色板和画幅
- [ ] 6. 构造精确文字生图指令并生成
- [ ] 7. 核对文字、图文相关性、移动端可读性与系列感
- [ ] 8. 不合格则按 recovery 做一次单点修正
- [ ] 9. 生成抖音 / 小红书可复制内容与 hashtag
- [ ] 10. 交付图片路径、最终文案、平台内容和模式摘要
```

- 研究与选题时读取 [references/topic-research.md](references/topic-research.md)。
- 处理具体内容领域和敏感边界时读取 [references/content-domains.md](references/content-domains.md)。
- 原创、改写、评分和强调文字时读取 [references/copy-and-hooks.md](references/copy-and-hooks.md)。
- 选择配图关系时读取 [references/image-relations.md](references/image-relations.md)。
- 选择风格和维持结果墙一致性时读取 [references/styles-and-series.md](references/styles-and-series.md)。
- 生成发布文案时读取 [references/platform-output.md](references/platform-output.md)。
- 生成前后检查并修复时读取 [references/quality-and-recovery.md](references/quality-and-recovery.md)。
- 需要完整 YAML 参数时读取 [references/parameters.md](references/parameters.md)。

## Decision priorities

1. 用户最新明确要求
2. 用户提供的原文与修改权限
3. 目标平台和画幅
4. 文案的语义、情绪和核心张力
5. 系列美学约束
6. 默认参数

## Strong defaults

```yaml
source_mode: user_copy
copy_edit_level: light
content_domain: auto
engagement_goal: resonance
image_relation_mode: auto
style_mode: auto
ratio: 3:4
whitespace_level: high
visual_motif_count: 1
accent_count: 1
text_accuracy: exact
platforms: [xiaohongshu, douyin]
trend_research: auto
```

用途推定：小红书图文优先 `3:4`；Story、竖屏视频封面优先 `9:16`。用户明确指定时覆盖默认。

## Copy lock

生成前建立一份 `VERBATIM_COPY`，包括全部汉字、标点、引号和目标断行。

- `locked`：不得改字，只能在不改变顺序时断行。
- `light`：只修错字、标点和轻微语序；先展示修正版。
- `rewrite`：保留观点，允许重写。
- `original`：根据主题原创。

未经允许，不虚构作者、出处、事件、数字、日期或心理学结论。

## Visual translation rules

1. 只选一个主要视觉母题。
2. 让图片增加第二层含义，不机械罗列关键词。
3. 文案已有清晰隐喻时，优先将该隐喻视觉化，不另造无关隐喻。
4. 文字保持第一视觉中心；配图承担情绪、隐喻或叙事。
5. 承载核心文字与主要信息的主卡必须使用浅色系；外部背景可以深色或高对比，但不得把主卡反转为深底浅字。
6. 前景和背景必须通过明度、冷暖、材质或景深形成清晰区分。
7. 避免通用日出、道路、咖啡杯、背影和无理由装饰。
8. 情感主题聚焦具体关系结构，不用性别本质论或伪心理诊断制造流量。

## Image-generation contract

在图像 prompt 中明确写出：

1. 用途与画幅
2. 文案语义和核心视觉母题
3. 前景 / 背景层级
4. 构图和留白
5. 风格、材质与色板，并明确主卡采用浅色系
6. `Text (verbatim)` 原文及断行
7. 强调词与层级
8. 禁止额外文字、伪数据、logo 和水印
9. 与主题有关的具体 avoid 项

默认直接使用图像生成工具。较长中文连续两次无法准确生成时，改为“无文字背景 / 配图 + 确定性文字排版”的两段式流程。

## Delivery contract

完整任务默认交付：

```text
01. 最终图片
02. 图片内最终文案
03. 抖音发布文案
04. 抖音 hashtag
05. 小红书标题
06. 小红书正文
07. 小红书 hashtag
08. IMAGE_RELATION_MODE / STYLE_MODE / ratio 摘要
```

如果用户只请求其中一项，只交付所需部分。

## Final principle

**先决定这段话为什么值得被看见，再决定它应该被怎样看见。**
