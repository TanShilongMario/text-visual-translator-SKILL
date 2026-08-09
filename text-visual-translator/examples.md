# Usage Examples

## Complete workflow

```text
研究一下最近有共鸣的职场话题，选一条原创文案，做成 3:4 文字卡，并给我抖音和小红书发布内容。
```

执行：趋势研究 → 候选评分 → 原创文案 → 图文关系 → 生图 → 核字 → 平台内容。

## User copy with light edit

```text
这条文案可以修错字和语序，直接出图：
所谓的降本增效……
```

默认 `copy_edit_level: light`，先锁定修正版，再生成。

## Relationship topic

```text
做一条关于婚姻里“一个人在生活，另一个人在验收”的图文，不要制造男女对立。
```

优先 `content_domain: marriage`、`image_relation_mode: symbolic_structure`。

## Family of origin

```text
围绕“懂事是没人接住时自己学会的”做一张克制的情绪卡。
```

避免诊断和创伤猎奇；可用 `symbolic_object` 或 `atmospheric_echo`。

## Directions only

```text
先不要生成，给我三个差异明显的视觉方向。
```

只给最多三个方向，每个包含图文关系、视觉母题、风格和比例。

## Platform package only

```text
这张图帮我配抖音和小红书文案、标题和 hashtag。
```

不重新生成图片。当前热门标签只有在核实后使用。

## YAML

```yaml
skill: text-visual-translator
source_mode: user_topic
copy_edit_level: original
content_domain: workplace_reality
engagement_goal: comments
image_relation_mode: literalized_metaphor
style_mode: refined_metal_report
ratio: 3:4
platforms: [xiaohongshu, douyin]
```
