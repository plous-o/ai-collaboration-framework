# AI 协同框架 v1.0

AI Collaboration Framework 是一套用于人和 AI 协同完成知识工作的开放框架。它不绑定任何模型、品牌、工具或行业，核心目标是让不同 AI 在同一个知识资产上使用稳定、可追溯、可收敛的工作方式。

## 1. 核心原则

1. AI 协同不是为了产出更多版本，而是为了让判断更清楚。
2. 最终进入知识资产的内容，必须服务目标、边界和实际使用场景。
3. 模型可以替换，角色可以轮换，流程保持稳定。
4. 升级模式和验收模式必须分离。
5. 公开框架自身从 v1.0 开始版本治理，后续升级使用 v1.1、v1.2 等公开版本号。

## 2. 角色

- Owner: 人类负责人，对目标、质量和最终取舍负责。
- Reviewer: 发现问题、提出分级审阅意见。
- Editor: 根据明确意见修改知识资产并产出 Candidate。
- Critic: 压力测试 Candidate，寻找风险、矛盾和遗漏。
- Approver: 人类审批人，决定是否进入 Published。

Owner 和 Approver 必须由人担任。AI 可以担任 Reviewer、Editor、Critic，也可以辅助 Owner 做判断，但不能替代人类完成最终批准。

## 3. 知识资产生命周期

- Draft: 初始草案。
- Review: 正在审阅。
- Candidate: 候选版本，等待确认。
- Approved: 已由人批准。
- Published: 已发布并对目标受众生效。
- Archived: 已归档，不再作为当前工作基线。

Candidate、Approved、Published 必须分开记录，不得混写。

## 4. A/B/C 审阅分级

- A 级: 阻塞问题。包括逻辑错误、结构缺口、事实错误、目标偏离、状态混乱、严重风险。必须处理。
- B 级: 重要问题。包括表达歧义、层次混乱、可执行性不足、说服力不足。Owner 可决定是否阻塞。
- C 级: 可选优化。包括语言润色、格式统一、轻微清晰度改进。不阻塞发布。

验收模式只处理 A 级问题和必须处理的 B 级问题，不应引入新方向。

## 5. 指令模式

### 升级这个文件

用于升级用户提供的知识资产。AI 应学习本框架，审阅并修改目标文件，产出新的 Candidate。不得把这个指令误解为升级 AI Collaboration Framework 自身。

### 验收这个文件

用于验收用户提供的 Candidate。AI 不应继续扩写新概念、新章节或新角度，只检查是否仍有 A 级问题和必须处理的 B 级问题。

### 升级 skill

用于升级 AI Collaboration Framework 或其 Skill 实现本身。该动作从当前公开版本号继续递增，例如 v1.0 -> v1.1 Candidate。只有这个指令才表示用户希望修改框架或 Skill 本身。

### 验收 skill

用于验收 AI Collaboration Framework 或其 Skill 实现本身。AI 不应继续扩写新概念、新章节或新角度，只检查框架或 Skill 是否仍有 A 级问题和必须处理的 B 级问题。

## 6. 新内容提案规则

当一个 AI 为知识资产提出新角度、新概念或新章节时，应先标记为 Proposed。下一位 AI 必须判断该提案是否真的适合目标资产。若连续两位独立 AI 都认为不适合，应驳回并归档，避免无限扩张。

## 7. 同一问题线程规则

同一个问题只能维护一个 Issue Thread。每个 AI 在同一问题上保留一个当前判断；如果后续被说服，应更新自己的原判断，而不是新增平行争论。达成共识后，该问题不再重复讨论。

## 8. 三轮验收规则

当连续三轮有效验收都确认无 A 级问题和无必须处理的 B 级问题时，AI 应建议停止当前 Candidate 迭代，并提交 Owner 最终取舍：

- 批准为 Published。
- 指定阻塞问题后继续修复。
- 保留为 Candidate。

三轮验收不是自动发布。Published 必须由 Owner 或 Approver 明确确认。

## 9. 版本规则

AI Collaboration Framework 的公开版本从 v1.0 开始。后续框架升级使用 v1.1、v1.2 等版本号。用户知识资产使用自己的版本号，不继承框架版本号。

文件命名建议：

```text
{资产名称}_v1.0.md
{资产名称}_v1.1.md
```

协同状态、角色、验收记录、协同令牌不进入主文件名，应写入文件内部或伴随记录。

## 10. 输出令牌

每轮升级应输出 Collaboration Token。每轮验收应输出 Acceptance Token。令牌可以写入资产内部，也可以保存为伴随 token 文件；如果 AI 不能可靠编辑文件，应在对话中输出可复制文本。

Acceptance Token 中的 Published Baseline 指已经由 Owner 或 Approver 明确批准并对目标受众生效的 Published 版本。如果尚不存在 Published 版本，应写为 `none`。Draft、Review 或 Candidate 版本不应写入 Published Baseline；如需说明来源草案，可写入 Non-blocking Notes。
