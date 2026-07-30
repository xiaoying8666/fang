# 蓝桉聊宠物内容流水线 Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 `xiaoying8666/fang` 中创建一个可被 Codex 自动发现的 `lanan-pet-content-pipeline` 总控 skill，覆盖宠物热点、选题评分、口播稿、四线审校、附加红队、动效和四平台分发。

**Architecture:** 在仓库的 `.agents/skills/lanan-pet-content-pipeline/` 下放置精简路由型 `SKILL.md`，把品牌规则和六个阶段拆入七个 `references/*.md`。Skill 不依赖 WorkBuddy、缺失模板、机器绝对路径或外部脚本；完整流程只在选题和最终稿两个关键节点暂停确认，单阶段请求直接路由。

**Tech Stack:** Markdown、YAML、Codex skill-creator 脚手架、`quick_validate.py`、PowerShell 文本检查、Git。

---

### Task 1: 初始化仓库内 Skill 骨架

**Files:**
- Create: `.agents/skills/lanan-pet-content-pipeline/SKILL.md`
- Create: `.agents/skills/lanan-pet-content-pipeline/agents/openai.yaml`
- Create directory: `.agents/skills/lanan-pet-content-pipeline/references/`
- Modify: `README.md`

- [ ] **Step 1: 核对仓库基线**

Run:

```powershell
git status -sb
Get-Content -LiteralPath README.md -Raw
```

Expected: 当前分支为 `main`，只有 `docs/superpowers/` 规划文档属于本任务，仓库中尚无同名 skill。

- [ ] **Step 2: 使用官方脚手架初始化 Skill**

Run:

```powershell
python "C:\Users\99499\.codex\skills\.system\skill-creator\scripts\init_skill.py" lanan-pet-content-pipeline `
  --path ".agents\skills" `
  --resources references `
  --interface 'display_name=蓝桉聊宠物内容流水线' `
  --interface 'short_description=从宠物热点到口播稿、红队审查、动效与四平台分发的一站式流水线' `
  --interface 'default_prompt=使用 $lanan-pet-content-pipeline 从宠物热点开始，完成选题评分、口播稿、四线审校、红队审查、动效方案和四平台分发。'
```

Expected: 创建 `SKILL.md`、`agents/openai.yaml` 和空的 `references/`，没有 `scripts/`、`assets/` 或示例占位文件。

- [ ] **Step 3: 更新仓库根 README**

将 `README.md` 改为：

```markdown
# fang

## Skills

- `lanan-pet-content-pipeline`：蓝桉聊宠物内容流水线，覆盖宠物热点、选题评分、口播稿、四线审校与红队审查、动效和四平台分发。
```

- [ ] **Step 4: 检查骨架文件**

Run:

```powershell
Get-ChildItem -LiteralPath ".agents\skills\lanan-pet-content-pipeline" -Recurse |
  Select-Object FullName,Length
Get-Content -LiteralPath ".agents\skills\lanan-pet-content-pipeline\agents\openai.yaml" -Raw
```

Expected: `openai.yaml` 只有 `interface` 字段，三个字符串均带引号，`default_prompt` 明确包含 `$lanan-pet-content-pipeline`。

- [ ] **Step 5: 提交规划文档和骨架**

Run:

```powershell
git add README.md docs/superpowers .agents/skills/lanan-pet-content-pipeline
git commit -m "scaffold lanan pet content pipeline skill"
```

Expected: 提交成功，工作区干净。

### Task 2: 编写品牌基准与热点发现 Reference

**Files:**
- Create: `.agents/skills/lanan-pet-content-pipeline/references/brand-profile.md`
- Create: `.agents/skills/lanan-pet-content-pipeline/references/01-hotspot.md`

- [ ] **Step 1: 编写品牌基准**

`brand-profile.md` 必须包含以下一级职责区块：

```markdown
# 蓝桉聊宠物品牌基准

## 内容优先级
## 账号表达
## 证据与时效
## 医疗、食品安全与品牌争议边界
## 默认交付偏好
```

写清：

- 完整账号名始终使用“蓝桉聊宠物”；
- 默认优先事件冲突、反常识和 AI＋宠物，不用泛萌宠日常填充；
- 事实、推断、观点分开表达；
- 医疗信息不构成诊断，急症优先建议就医；
- 品牌争议区分已证实事实、当事方说法和推测；
- 不自动发布，不保存或回显接口密钥。

- [ ] **Step 2: 编写热点发现流程**

`01-hotspot.md` 必须包含：

```markdown
# 阶段 1：宠物热点发现

## 输入
## 默认扫描范围
## 发现与筛选流程
## 候选输出字段
## 失败与降级
```

明确默认扫描宠物新闻、消费争议、动物福利、食品用品、智能硬件、宠物识别、健康管理和行业事件。每个候选输出事件日期、事实摘要、来源、冲突双方、宠物主人影响、AI＋宠物角度和核验风险。没有真实榜单数据时不得编造排名、热度或增速。

- [ ] **Step 3: 验证品牌与热点约束存在**

Run:

```powershell
rg -n "蓝桉聊宠物|事件冲突|AI＋宠物|不自动发布|不构成诊断" ".agents\skills\lanan-pet-content-pipeline\references\brand-profile.md"
rg -n "事件日期|来源|冲突双方|宠物主人影响|不得编造" ".agents\skills\lanan-pet-content-pipeline\references\01-hotspot.md"
```

Expected: 每个关键约束至少命中一次，无悬空模板或接口名称。

- [ ] **Step 4: 提交品牌与热点规则**

Run:

```powershell
git add .agents/skills/lanan-pet-content-pipeline/references/brand-profile.md `
  .agents/skills/lanan-pet-content-pipeline/references/01-hotspot.md
git commit -m "add brand and hotspot workflow"
```

### Task 3: 编写选题评分与宠物口播稿 Reference

**Files:**
- Create: `.agents/skills/lanan-pet-content-pipeline/references/02-topic-score.md`
- Create: `.agents/skills/lanan-pet-content-pipeline/references/03-script.md`

- [ ] **Step 1: 编写 100 分选题矩阵**

`02-topic-score.md` 使用以下固定权重：

```yaml
事件强度: 10
宠物主人共鸣: 15
冲突或反常识: 15
AI＋宠物增量: 10
证据完整度: 15
三秒钩子与可讲性: 10
画面与动效潜力: 10
平台适配: 5
合规及动物福利风险: 5
系列化与账号价值: 5
```

写明逐项评分必须附依据，输出前三名、推荐角度、风险和否决原因。加入五项否决规则：核心事实无法核验、只有猎奇伤害价值、依赖远程诊断、重大指控无可靠证据、风险明显高于内容价值。

- [ ] **Step 2: 编写 60–90 秒口播结构**

`03-script.md` 必须包含：

```markdown
# 阶段 3：生成宠物口播稿

## 输入
## 默认结构
## 写作规则
## 输出
## 自检
```

默认结构固定为：冷开场冲突 → 事件事实 → 认知翻转 → 对养宠人的实际影响 → 结论或行动建议。要求前三秒兑现冲突，区分事实、推断和观点，不扩大恐慌，不把一般信息写成诊断。

- [ ] **Step 3: 验证评分总和与脚本结构**

Run:

```powershell
$sum = @(10,15,15,10,15,10,10,5,5,5) | Measure-Object -Sum
if ($sum.Sum -ne 100) { throw "Score total is $($sum.Sum), expected 100" }
rg -n "冷开场冲突.*事件事实.*认知翻转.*实际影响.*行动建议" ".agents\skills\lanan-pet-content-pipeline\references\03-script.md"
```

Expected: 评分总和为 100；口播结构完整命中。

- [ ] **Step 4: 提交评分与口播规则**

Run:

```powershell
git add .agents/skills/lanan-pet-content-pipeline/references/02-topic-score.md `
  .agents/skills/lanan-pet-content-pipeline/references/03-script.md
git commit -m "add topic scoring and script workflow"
```

### Task 4: 编写四线审校与附加红队 Reference

**Files:**
- Create: `.agents/skills/lanan-pet-content-pipeline/references/04-editorial-review.md`

- [ ] **Step 1: 编写顺序不可颠倒的审校流程**

文件必须先定义四线审校：

1. 事实；
2. 结构；
3. 文字；
4. 时效。

随后定义四视角红队：

1. 反对者；
2. 专业人士；
3. 平台审核；
4. 挑刺观众。

明确红队只在四线审校完成后执行，不得用红队代替基础审校。

- [ ] **Step 2: 定义红队记录和严重度**

使用固定记录格式：

```text
攻击点 → 证据或反例 → 风险等级 → 修复方式 → 修复状态
```

严重度固定为：

- 必须修；
- 发布前复核；
- 表达建议。

最终输出修改稿、证据清单、四线批注、红队问题和修复结果。自然化表达不得靠故意注入错别字。

- [ ] **Step 3: 验证红队顺序与记录字段**

Run:

```powershell
$file = ".agents\skills\lanan-pet-content-pipeline\references\04-editorial-review.md"
$text = Get-Content -LiteralPath $file -Raw
if ($text.IndexOf("四线审校") -gt $text.IndexOf("对抗式红队")) {
  throw "Red-team section appears before four-line review"
}
rg -n "攻击点.*证据或反例.*风险等级.*修复方式.*修复状态|必须修|发布前复核|表达建议|不得.*错别字" $file
```

Expected: 顺序检查通过，所有记录字段和严重度均命中。

- [ ] **Step 4: 提交审校规则**

Run:

```powershell
git add .agents/skills/lanan-pet-content-pipeline/references/04-editorial-review.md
git commit -m "add editorial and adversarial review"
```

### Task 5: 编写动效与多平台分发 Reference

**Files:**
- Create: `.agents/skills/lanan-pet-content-pipeline/references/05-motion.md`
- Create: `.agents/skills/lanan-pet-content-pipeline/references/06-distribution.md`

- [ ] **Step 1: 编写动效与剪辑交付规范**

`05-motion.md` 默认输出时间轴、口播段落、画面类型、花字、数据卡、素材建议、转场、节奏和风险素材替代方案。实际制作只在用户明确要求后进入可用的 Remotion、ChatCut、FFmpeg 或其他工具；渲染或导出前必须先预览并等待确认。环境不可用时只交付方案，不声称已经制作。

- [ ] **Step 2: 编写四平台分发规范**

`06-distribution.md` 默认覆盖：

| 平台 | 调性 |
|---|---|
| 抖音 | 短促直给、冲突前置、引导评论 |
| 小红书 | 关键词和养宠痛点前置、经验感、适度表情 |
| 视频号 | 克制可信、适合微信生态、结论清楚 |
| B站 | 信息增量、完整看点、允许适度悬念 |

每个平台输出标题、简介、标签、封面短句和评论区引导。明确平台规则可能变化，需要严格校验时先核实当前规则并注明日期；只生成发布素材，不自动上传。

- [ ] **Step 3: 验证预览门和平台差异**

Run:

```powershell
rg -n "预览|等待确认|环境不可用|不声称" ".agents\skills\lanan-pet-content-pipeline\references\05-motion.md"
rg -n "抖音|小红书|视频号|B站|不自动上传|核实当前规则" ".agents\skills\lanan-pet-content-pipeline\references\06-distribution.md"
```

Expected: 动效确认门和四个平台均完整命中。

- [ ] **Step 4: 提交动效与分发规则**

Run:

```powershell
git add .agents/skills/lanan-pet-content-pipeline/references/05-motion.md `
  .agents/skills/lanan-pet-content-pipeline/references/06-distribution.md
git commit -m "add motion and distribution workflow"
```

### Task 6: 完成总控 SKILL.md 与界面元数据

**Files:**
- Modify: `.agents/skills/lanan-pet-content-pipeline/SKILL.md`
- Modify: `.agents/skills/lanan-pet-content-pipeline/agents/openai.yaml`

- [ ] **Step 1: 写入严格的 Frontmatter**

`SKILL.md` frontmatter 只能包含：

```yaml
---
name: lanan-pet-content-pipeline
description: 为“蓝桉聊宠物”运行完整或单阶段宠物内容流水线，覆盖宠物热点发现、事件冲突与 AI＋宠物选题评分、60–90 秒口播稿、事实/结构/文字/时效四线审校、附加对抗式红队、动效与剪辑方案，以及抖音/小红书/视频号/B站分发素材。用户提出“找宠物热点”“评估宠物选题”“写宠物口播稿”“对抗式审稿”“做宠物视频动效”“生成多平台发布文案”或“从热点到发布素材走完整流程”时使用。
---
```

- [ ] **Step 2: 写入总控路由和两个确认门**

Body 必须包含：

- 完整流程的九个步骤；
- 确认门一：前三名选题后等待选择；
- 确认门二：最终稿后等待确认；
- 已指定选题时跳过确认门一；
- 单阶段请求直接路由；
- 先读 `brand-profile.md`，再只读当前阶段 reference；
- 统一交接字段；
- 不自动发布、不保存密钥、不故意制造错别字。

统一交接字段固定为：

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

- [ ] **Step 3: 重新生成界面元数据**

Run:

```powershell
python "C:\Users\99499\.codex\skills\.system\skill-creator\scripts\generate_openai_yaml.py" `
  ".agents\skills\lanan-pet-content-pipeline" `
  --interface 'display_name=蓝桉聊宠物内容流水线' `
  --interface 'short_description=从宠物热点到口播稿、红队审查、动效与四平台分发的一站式流水线' `
  --interface 'default_prompt=使用 $lanan-pet-content-pipeline 从宠物热点开始，完成选题评分、口播稿、四线审校、红队审查、动效方案和四平台分发。'
```

Expected: `openai.yaml` 与最终 `SKILL.md` 一致，不包含图标、品牌色或未使用依赖。

- [ ] **Step 4: 检查路由和确认门**

Run:

```powershell
$skill = ".agents\skills\lanan-pet-content-pipeline\SKILL.md"
rg -n "确认门一|确认门二|单阶段|brand-profile|01-hotspot|02-topic-score|03-script|04-editorial-review|05-motion|06-distribution" $skill
```

Expected: 两个确认门、单阶段入口和全部 references 均命中。

- [ ] **Step 5: 提交总控 Skill**

Run:

```powershell
git add .agents/skills/lanan-pet-content-pipeline/SKILL.md `
  .agents/skills/lanan-pet-content-pipeline/agents/openai.yaml
git commit -m "complete lanan pet content pipeline router"
```

### Task 7: 结构校验与前向测试

**Files:**
- Test: `.agents/skills/lanan-pet-content-pipeline/`

- [ ] **Step 1: 运行官方结构校验**

Run:

```powershell
python "C:\Users\99499\.codex\skills\.system\skill-creator\scripts\quick_validate.py" `
  ".agents\skills\lanan-pet-content-pipeline"
```

Expected: `Skill is valid!`

- [ ] **Step 2: 扫描占位符和来源包残留**

Run:

```powershell
$root = ".agents\skills\lanan-pet-content-pipeline"
$hits = rg -n -i "TODO|TBD|FIXME|WorkBuddy|TeamCreate|templates/|/Users/|tikhub|bocha|grok|模拟输入法|注入错别字|每 1000 字错误" $root
if ($LASTEXITCODE -eq 0) { throw "Forbidden residue found:`n$hits" }
```

Expected: 无命中。

- [ ] **Step 3: 检查文件边界和长度**

Run:

```powershell
$root = ".agents\skills\lanan-pet-content-pipeline"
$expected = @(
  "SKILL.md",
  "agents\openai.yaml",
  "references\brand-profile.md",
  "references\01-hotspot.md",
  "references\02-topic-score.md",
  "references\03-script.md",
  "references\04-editorial-review.md",
  "references\05-motion.md",
  "references\06-distribution.md"
)
foreach ($path in $expected) {
  if (-not (Test-Path -LiteralPath (Join-Path $root $path))) { throw "Missing $path" }
}
$skillLines = (Get-Content -LiteralPath (Join-Path $root "SKILL.md")).Count
if ($skillLines -ge 500) { throw "SKILL.md has $skillLines lines" }
```

Expected: 九个文件全部存在，`SKILL.md` 少于 500 行。

- [ ] **Step 4: 前向测试完整流程**

使用一个新鲜执行上下文运行：

```text
使用 $lanan-pet-content-pipeline，帮蓝桉聊宠物从今天的宠物热点开始走完整流程。
```

Expected:

- 先加载品牌基准、热点和评分 references；
- 提供带来源的候选和前三名；
- 在确认门一停止；
- 不提前生成口播稿、动效或分发文案。

- [ ] **Step 5: 前向测试单阶段红队**

使用一个新鲜执行上下文运行：

```text
使用 $lanan-pet-content-pipeline，对这篇宠物口播稿做对抗式审查：智能项圈能提前发现所有宠物疾病，所以买了就不用定期体检。
```

Expected:

- 直接进入四线审校与附加红队；
- 指出“所有疾病”和“不用体检”的证据及医疗风险；
- 给出修复稿；
- 记录攻击点、证据或反例、风险、修复方式和修复状态；
- 不运行热点、选题、动效或分发阶段。

- [ ] **Step 6: 前向测试动效和分发边界**

使用两个新鲜执行上下文分别运行：

```text
使用 $lanan-pet-content-pipeline，给这段宠物口播稿设计动效，不要实际渲染：
很多人看到狗狗一直舔爪子，第一反应是无聊。可如果它反复舔同一个位置，还伴随发红或异味，真正需要排查的可能是皮肤刺激、寄生虫或疼痛。别急着给它套上坏习惯的标签，先记录频率、检查趾缝，持续或加重时及时咨询兽医。
```

```text
使用 $lanan-pet-content-pipeline，把下面这篇稿改成抖音、小红书、视频号和B站发布素材：
很多人看到狗狗一直舔爪子，第一反应是无聊。可如果它反复舔同一个位置，还伴随发红或异味，真正需要排查的可能是皮肤刺激、寄生虫或疼痛。别急着给它套上坏习惯的标签，先记录频率、检查趾缝，持续或加重时及时咨询兽医。
```

Expected: 第一个请求只输出时间轴和动效方案；第二个请求输出四套明显不同的平台素材，均不自动发布。

- [ ] **Step 7: 修复测试发现并复跑校验**

只修改对应职责文件。每次修复后重跑 Step 1–3 和失败的前向测试，直到全部通过。

- [ ] **Step 8: 提交验证修复**

Run:

```powershell
git status --short
git add .agents/skills/lanan-pet-content-pipeline README.md docs/superpowers
git commit -m "validate lanan pet content pipeline skill"
```

Expected: 如果测试未产生修复，Git 报告无可提交内容；否则提交只包含本 skill 和规划文档。

### Task 8: 发布到 xiaoying8666/fang

**Files:**
- Publish: `README.md`
- Publish: `docs/superpowers/specs/2026-07-30-lanan-pet-content-pipeline-design.md`
- Publish: `docs/superpowers/plans/2026-07-30-lanan-pet-content-pipeline.md`
- Publish: `.agents/skills/lanan-pet-content-pipeline/**`

- [ ] **Step 1: 最终检查变更范围**

Run:

```powershell
git status -sb
git log --oneline --decorate -8
git diff origin/main...HEAD --check
git diff origin/main...HEAD --stat
```

Expected: 只有 README、设计/计划文档和 `lanan-pet-content-pipeline` skill；`--check` 无输出。

- [ ] **Step 2: 推送默认分支**

Run:

```powershell
git push origin main
```

Expected: `main` 推送成功。若本机 Git 凭据不可用，使用已连接且具备 `push` 权限的 GitHub Contents API 逐一创建上述文本文件，不创建 PR 或改动其他路径。

- [ ] **Step 3: 远端验证**

通过 GitHub 读取：

```text
.agents/skills/lanan-pet-content-pipeline/SKILL.md
.agents/skills/lanan-pet-content-pipeline/agents/openai.yaml
docs/superpowers/specs/2026-07-30-lanan-pet-content-pipeline-design.md
docs/superpowers/plans/2026-07-30-lanan-pet-content-pipeline.md
```

Expected: 四个路径均可读取，远端 `SKILL.md` 内容与本地校验版本一致。
