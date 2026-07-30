---
name: lanan-pet-content-pipeline
description: 为“蓝桉聊宠物”运行完整或单阶段宠物内容流水线，覆盖宠物热点发现、事件冲突与 AI＋宠物选题评分、60–90 秒口播稿、事实/结构/文字/时效四线审校、附加对抗式红队、动效与剪辑方案，以及抖音/小红书/视频号/B站分发素材。用户提出“找宠物热点”“评估宠物选题”“写宠物口播稿”“对抗式审稿”“做宠物视频动效”“生成多平台发布文案”或“从热点到发布素材走完整流程”时使用。
---

# 蓝桉聊宠物内容流水线

先读取 [references/brand-profile.md](references/brand-profile.md)。随后判断用户请求是完整流程还是单阶段：只读取当前阶段的 reference；完整流程则在需要进入下一步时再读取下一阶段 reference。不要一次加载全部阶段细节。

单阶段请求直接路由，不强制补跑热点、评分或其他无关前序，也不要求用户伪造完整交接包。用户已直接提供当前阶段核心对象（如选题或稿件）时，从该内容建立最小交接包：保留已提供字段，缺失字段明确标为`未提供`或`未知`，不得凭空补造。缺少会影响事实安全的来源时，在当前阶段核验或标为待补证；只有确实无法安全完成当前阶段时，才询问最少必要信息。

## 完整流程

按以下顺序推进：

1. 热点发现：读取 [references/01-hotspot.md](references/01-hotspot.md)。
2. 选题评分：读取 [references/02-topic-score.md](references/02-topic-score.md)。
3. **确认门一**：展示未否决的前三名及评分依据，暂停并等待用户选择。
4. 生成 60–90 秒宠物口播：读取 [references/03-script.md](references/03-script.md)。
5. 四线审校：读取 [references/04-editorial-review.md](references/04-editorial-review.md)，先完成事实、结构、文字、时效四线。
6. 附加对抗式红队并修复：仍按 `04-editorial-review.md`，只在四线审校之后运行红队。
7. **确认门二**：展示具体的最终干净修订稿，暂停并等待用户确认。
8. 动效与剪辑方案：读取 [references/05-motion.md](references/05-motion.md)。
9. 抖音、小红书、视频号、B站分发素材：读取 [references/06-distribution.md](references/06-distribution.md)。

用户已明确指定具体选题时跳过确认门一。确认门二不得跳过：展示具体最终稿及版本后暂停；用户在后续回复中明确指向该稿并批准即可继续。当前请求已提供具体最终稿且明确批准时，也可满足确认门二。“继续”“全自动”或未指向具体稿件的泛泛表达不算批准。两个确认门都是真实暂停点。

## 单阶段路由

- 找热点、热点候选或核验：`01-hotspot.md`
- 选题评估、排序或评分：`02-topic-score.md`
- 口播稿、钩子或录制稿：`03-script.md`
- 四线审校、对抗式审查或红队：`04-editorial-review.md`（四线在前，附加红队在后）
- 动效、剪辑节奏或预览：`05-motion.md`
- 抖音、小红书、视频号、B站发布素材：`06-distribution.md`

## 阶段交接

用户不必填写 YAML。完整流程的阶段之间必须原样无损传递以下完整字段；单阶段直达时，只从用户已给的核心对象建立最小交接包，将缺失字段写为`未提供`或`未知`。两种情况都不依赖隐含聊天上下文，也不凭空补造内容。

```yaml
topic:
event_date:
event_summary:
sources:
conflict:
pet_owner_impact:
ai_pet_angle:
score:
selected_angle:
risks:
script:
claims:
review_status:
red_team_findings:
motion_beats:
platform_copy:
```

完整流程中，各 reference 规定的预计时长、录制备注、证据台账、四线记录、发布日复核清单、未解决风险、`motion_status`、预览确认记录、素材权利台账、规则核验等扩展字段必须继续追加并逐阶段无损保留。不得为适配这 16 个核心字段而合并、删除、覆盖或重命名任何已有字段。

动效和分发还必须遵守对应 reference 中的 `review_status`、`motion_status`、预览版本与确认记录、素材权利台账及发布门禁；不得因进入下一阶段改变或绕过这些状态。

## 执行边界

- 本 skill 永远只生成方案、稿件、发布素材或交接包；不处理账号登录、凭据或任何平台上传、发布动作。即使用户明确要求上传，也说明该操作不在本 skill 范围内，并交付可手动发布的素材；绝不使用任何平台操作工具。
- 不保存或回显密钥、令牌或其他凭据。
- 不故意制造错别字，不伪造来源、引语、反例、评论或完成状态。
- 始终使用完整名称“蓝桉聊宠物”。
