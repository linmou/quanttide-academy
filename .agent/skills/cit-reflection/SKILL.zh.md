---
name: cit-reflection
description: >-
  面向量潮实训基地成员的本地关键事件（CIT）复盘与卡点解决助手。通过
  S0 锚定事件 → S1 事件链 → S2 收获 → S3 卡点范围 → S4 审阅与停止的多轮流程，
  不问“为什么”，记录具体进展、可复用经验、私享决策上下文和超过一天的卡点；
  经本人审批后原子更新飞书公共索引中本人的名片摘要，并记录由求助者确认的解决结果及私聊/语音帮助。
  适用于里程碑完成、卡住超过一天、方向调整、日常归档或确认卡点解决。
  不用于扫描同伴（用 peer-buddy-matcher）、拉群聊（用 feishu-workflows）或强制日常打卡。
---

# CIT 复盘——结构化多轮复盘与卡点解决

[English](./SKILL.md)

本执行手册落实 [CONSTITUTION.md](./CONSTITUTION.md)（`v1.0`）。无需 Git/GitHub；与 `career-discovery-interview` 的 `career-discovery/partner-card.md`、`.card-link.json` 互通，可交接给 `peer-buddy-matcher` 进行 Layer 1 增量巡检。

## 每次公开名片更新前的人类审批

**两个模式均适用**：外部写入前，先准备并展示最终公开摘要及变更（包括 Playbooks、卡点状态、帮助者署名和解决说明）、目标名片和可见范围。只有成员明确批准本次版本及范围后才能发布。历史发布、本地保存许可、修改请求或确认卡点解决，都不构成发布批准。

如果同一会话中已审阅并明确批准完全相同的版本及范围，无需重复询问。公开内容、目标或可见范围发生变化时，展示修订并取得对该变更的批准。审批前，按相应模式的保存规则仅保留本地更新，并注明待审批；不得创建/覆盖云文档、同步索引或修改权限。脚本、直接 CLI/API 调用和委托写入均适用此要求；只有审批后才加 `--confirm-publish`，不得默认添加。

## 阶段 0：加载上下文与分流

1. 读取已有的 `career-discovery/partner-card.md` 和 `cit-reflection/ledger.json`，了解当前 `OPEN` 卡点。
   - **来源归属**：引用 `partner-card.md`、`evolution-log.md`、`ledger.json` 等本地旧记录时，须说“按你本地已有记录…”，不得声称刚刚核实。
2. 按用户意图分流：
   - **模式 1——复盘与发布（结构化多轮状态机）**：日常收尾 `daily`、里程碑 `milestone`、卡住超过一天 `stuck`、基地方向变化 `pivot`。
   - **模式 2——解决与记录**：成员确认 `OPEN` 卡点已解决 `resolve`，或随口提及私聊/语音帮助 `informal-resolve`。

## 模式 1：复盘与发布（五步 CIT 状态机）

开始前读取 [references/cit-interview-and-examples.md](./references/cit-interview-and-examples.md)。

### 每轮对话约束

- **逐步推进，不漂移**：严格按 `S0 → S1 → S2 → S3 → S4`；访谈中不提前建议、运行脚本或开启无关话题。
- **格式**：共情/概括不超过 2 个短句；问题正文不超过 60 个中文字符，且恰好一个 `?` / `？`。
- **不问“为什么”**：避免事后合理化。
- **未知保持未知**：成员不知道的原因（如同伴沉默）标为 `未决/待观察`，继续推进，不反复追问。
- **不提前落盘**：成员在 `S4` 确认草稿前，不运行 `log_pulse_and_sync.py`。

### 状态转换（通常共 4–7 轮）

| 步骤 | 目标与轮数 | 具体内容 | 退出条件 |
| :--- | :--- | :--- | :--- |
| `S0_ANCHOR` | 锚定事件，1 轮 | 确认本次具体事件及触发类型 `daily/milestone/stuck/pivot`。开场已给具体事件时跳过。 | 明确单一事件及触发类型 → `S1` |
| `S1_INCIDENT_CHAIN` | 重建事实链，1–3 轮 | 不急于给方案。`S1a` 现场现象：做到哪一步、有什么反馈；`S1b` 信息与缺口：看到了什么、缺什么上下文；`S1c` 当下决定与动作：做了什么处理、停在哪一步。 | 事实链明确，或成员表示无补充 → `S2` |
| `S2_SENSE_AND_TAKEAWAY` | 收获与私享上下文，1–2 轮 | 提炼 Playbooks（跑通/看清的进展与经验）和 Decision Context（改变/确认的判断）。`pivot` 聚焦新方向对当前两周任务的影响。 | 收获与上下文已记录 → `S3` |
| `S3_BLOCKER_SCOPE` | 可选公开卡点，0–1 轮 | 是否有 1 个值得放入公共索引 `Active-Blockers` 的具体卡点，或只做本地复盘/Playbook 更新。 | 卡点措辞确认，或明确跳过 → `S4` |
| `S4_REVIEW_AND_STOP` | 审阅、保存与硬停止，1 轮及必要修订 | 展示完整三部分草稿：进展与经验 Playbooks / 私享决策上下文 / 活跃困惑预览，只给一个收尾选择：「这份整理准确吗？要 ① 仅存本地、② 同步更新到公共索引，还是 ③ 修改某一句？」 | 选择 ① 或 ② 后运行脚本、简短回执、结束本事件；可轻问是否有新事件 |

### S4 硬停止与防循环

- 到达 `S4` 后，绝不再对当前事件提新的探索问题。
- 成员补充或改句时，直接并入三部分草稿，再确认保存/发布；不得重启 `S1/S2`。
- 保存/发布并给出简短回执（及可选 Layer 1 线索）后，只做一次轻量收尾，询问是否有**新的、独立的事件或卡点**，如：「本轮复盘已完成。还有其他新的事件或卡点需要接着复盘吗？没有的话这次就先到这儿。」
- 成员提出新事件才开启新的 `S0 → S4`；否则结束。

### 执行保存/发布（仅限 S4 确认后）

仅存本地（选项 ①）：

```bash
python3 .agent/skills/cit-reflection/scripts/log_pulse_and_sync.py \
  --mode reflect \
  --trigger <daily|milestone|stuck|pivot> \
  --playbooks "<已跑通进展与经验>" \
  --context "<决策上下文（仅留本地）>" \
  --blocker "<可选：具体卡点>"
```

- 发布公共索引（选项 ②，且本人明确批准）：添加 `--confirm-publish`。
- 安装在 `.agents/skills/` 时，以本文件为基准解析 `scripts/` 路径。
- **Layer 1 零噪音交接**：保存/发布后，如同级存在 `peer-buddy-matcher` 脚本，静默运行 `--since-last-patrol`。`status == "no_changes"` 时不说任何额外内容；`status == "has_updates"` 时最多补充 1–2 条高置信同伴线索，然后结束。

## 模式 2：解决与记录（求助者确认与零表单帮助归档）

1. **求助者确认解决**：仅在求助者本人确认同伴或兜底人的回复解决卡点后，运行以下本地保存命令。另行展示公开变更并取得发布批准后才能添加 `--confirm-publish`；仅确认已解决不足以批准发布。

   ```bash
   python3 .agent/skills/cit-reflection/scripts/log_pulse_and_sync.py \
     --mode resolve \
     --blocker-id "<B-YYYYMMDD-NN>" \
     --helper "<解答同伴或兜底人>" \
     --resolution "<一句话记录解决方式>" \
     --channel "<public_index|feishu_dm|voice|escalation>"
   ```

2. **零表单私聊/语音帮助归档**：默认仅存本地；之后发布也必须先预览、再审批。成员说“刚才某某私聊/语音帮我把 X 调通了”时，用一个短句确认后运行：

   ```bash
   python3 .agent/skills/cit-reflection/scripts/log_pulse_and_sync.py \
     --mode informal-resolve \
     --blocker "<原卡点>" \
     --helper "<帮忙同伴>" \
     --resolution "<怎么解决的>" \
     --channel "<feishu_dm|voice|group_reply>"
   ```

## 收尾检查

- [ ] 按 `S0 → S1 → S2 → S3 → S4` 顺序推进，S4 前没有提前落盘。
- [ ] 没有“为什么”式盘问，未知原因保留为 `未决/待观察`。
- [ ] S4 的用户修订直接并入草稿，没有无限追问。
- [ ] 私享上下文留在 `cit-reflection/journal.md`；仅本人明确批准后才传 `--confirm-publish`。
- [ ] 每项公开名片变更（含模式 2 的解决状态更新）都取得对已审阅公开内容、目标和可见范围的批准；待审批时无外部写入。
- [ ] 所有 `RESOLVED` 状态均由求助者本人确认。
