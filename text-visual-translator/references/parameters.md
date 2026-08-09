# Parameter Schema

```yaml
skill: text-visual-translator

source_mode: user_copy | user_topic | research_derived
copy_edit_level: locked | light | rewrite | original

content_domain:
  # workplace_reality | intimate_relationship | marriage
  # gendered_emotion | family_of_origin | personal_growth
  # loneliness | friendship | emotional_healing | auto

engagement_goal: resonance | comments | saves | shares | reflection
content_hook:
  # unspoken_truth | expectation_reversal | unequal_exchange
  # hidden_cost | identity_conflict | metaphor_resolution
  # quiet_question | auto

image_relation_mode:
  # literalized_metaphor | atmospheric_echo | narrative_fragment
  # symbolic_structure | symbolic_object | abstract_echo
  # quiet_counterpoint | auto

style_mode:
  # refined_metal_report | blurred_nature_letter | adult_picturebook
  # rounded_monoline_blocks | editorial_gradient
  # paper_cut_structure | minimal_watercolor_note | auto

ratio: 3:4 | 9:16 | 1:1 | custom
whitespace_level: medium | high | very_high
visual_motif_count: 1
accent_count: 0 | 1
text_accuracy: exact
trend_research: auto | on | off
platforms: [xiaohongshu, douyin]

text_content: ""
highlight_text: []
author_or_source: null
```

## Recommended default

```yaml
source_mode: user_copy
copy_edit_level: light
content_domain: auto
engagement_goal: resonance
content_hook: auto
image_relation_mode: auto
style_mode: auto
ratio: 3:4
whitespace_level: high
visual_motif_count: 1
accent_count: 1
text_accuracy: exact
trend_research: auto
platforms: [xiaohongshu, douyin]
```
