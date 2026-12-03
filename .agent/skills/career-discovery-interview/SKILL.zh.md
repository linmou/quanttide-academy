---
name: career-discovery-interview
description: >-
  为量潮实训基地学员开展由本人掌握的本地启发式职业探索访谈或实战后的自我认知更新。
  先发现飞书云文档与知识库节点，映射诊断问题，经用户选择许可后才读取正文；
  可用脱敏群聊场景作为后备。把静态入门问卷变成超短、单焦点对话，
  维护 career-discovery/ 下的 profile.md 和 evolution-log.md 私享活档案，
  并可发布或原位更新飞书个人主页名片（DocxXML、内嵌 HTML5 Bento 网格、可点击头像一键私聊），
  供放入个人签名。无需 Git/GitHub。适用于澄清兴趣、区分优势与新手恐惧、时间红线、
  多目标取舍、复盘实战如何改变自我认知，或创建/更新搭档匹配名片。
  不用于社群促活、催群聊发言、出勤评分或集中式人事筛选。
---

# 职业探索与持续自我认知——Agent 执行手册

[English](./SKILL.md)

本手册是 [CONSTITUTION.md](./CONSTITUTION.md)（`v1.0`）的执行状态机。规范原则和伦理边界见章程；执行步骤、状态转换、工具调用和产物编译遵循本文件。

## 每次名片发布前的人类审批

适用于飞书主页和公共索引名片的首次发布及**此后每次修改**，包括摘要补登记，以及 Offer、Seek、Avoid、时间安排、Playbooks、卡点状态等更新。

- 先准备本地草稿。申请审批前，展示最终公开文案（含主副标题和索引摘要）、已有名片的变更、目标位置及分享范围。不得仅为预览运行 `publish_partner_card.py`：即使没有 `--confirm-share`，该脚本也会写入飞书。
- 只有成员明确批准**本次版本和这些目标位置**后才能发布。修改名片的请求、历史发布、已有 `.card-link.json`、沉默或本地保存许可，都不等于发布批准。如果同一会话中已审阅并明确批准完全相同的版本及范围，无需重复询问。
- 审批后若公开内容、目标或可见范围发生变化，须展示修订并取得对变更的批准后再外部写入。审批前保留本地草稿并注明待审批；不得创建云文档、覆盖已发布名片、同步索引或修改分享权限。
- 一次审批可同时覆盖主页与索引，但只执行获批部分。直接 CLI/API 调用和委托写入同样适用。会话中的批准须对应已审阅版本及范围；发布参数只是执行控制，不是人类批准的证据。

## 阶段 0：预检（元数据发现与参考加载）

**首次回复前并行执行以下读取/命令**：

1. **检查本地活档案**：
   - 如有 `career-discovery/profile.md`，读取并记录 `Profile-Version`、`Current-Path` 和第四节的 14 天 MVP。
   - 检查 `career-discovery/.card-link.json`（保存 `feishu_doc_id`、`feishu_url`，可选 `registry_doc_id` / `registry_block_id`，用于主页和公共索引原位更新）。有 `feishu_doc_id` 而无 `registry_block_id` 表示此前发布未登记索引，可在阶段 3.3 提供补登记。
2. **发现飞书文档并映射诊断问题**：

   ```bash
   python3 .agent/skills/career-discovery-interview/scripts/discover_feishu_docs.py --mode discover
   ```

   安装在 `.agents/skills/` 或工作目录不同时，以本文件为基准解析脚本路径。
   - **绝不静默读取正文**：`discover` 只看标题、知识库空间和共享文档 token 等元数据，按以下五类映射问题：
     - A 公共第二大脑与治理章程库 `governance_wiki` → Ref 1 C/I、Ref 2 GM/SE，以及阶段 2.2 的证明/结项决议核验。
     - B 部门任务书与业务方案 `department_tasks`（推荐）→ Ref 1 第一节 RIASEC 六维任务场景、第二节第 2 项 80% 脚手架探针（B4/A2）。
     - C 个人实训日志与汇报 `work_logs_reports`（推荐）→ Ref 3 第四节第 1 项充能/耗能瞬间（B2）、Ref 1 第二节四象限证据、Ref 3 第五节实战复盘（Mode C）。
     - D 会议纪要与研讨区 `meeting_minutes`（推荐）→ Ref 2 第三节反愿景 T1–T9、Ref 3 第一节近期议题对齐。
     - E 私密/小组个人文档库 `personal_library`（仅明确选择）→ 默认不勾选，只有用户明确点名某篇才读取。
   - **可选群聊场景后备**：发现结果既非 `ok` 也非 `empty`，或用户偏好仅用群聊场景时，运行：

     ```bash
     python3 .agent/skills/career-discovery-interview/scripts/sample_feishu_scenes.py --max-chats 3 --snippets-per-chat 5
     ```

3. **按状态加载参考资料**：
   - 始终读取 [references/dialogue-and-copy-examples.md](./references/dialogue-and-copy-examples.md)，用于问题措辞、快选卡、脱敏和签名文案。
   - 无 `profile.md`（初次访谈）：并行读取三个诊断库：
     - Ref 1：[references/riasec-efficacy-questionnaire.md](./references/riasec-efficacy-questionnaire.md)
     - Ref 2：[references/career-anchors-antivision-questionnaire.md](./references/career-anchors-antivision-questionnaire.md)
     - Ref 3：[references/multi-objective-dyl-questionnaire.md](./references/multi-objective-dyl-questionnaire.md)
   - 已有 `profile.md`（回访）：读取 Ref 3 第五节；仅四象限或锚点变化时再读其余两份。

## 阶段 1：文档授权、模式选择与对话状态机

### 1.0 飞书正文读取前的授权

当 `discover_feishu_docs.py --mode discover` 发现可访问文档时：

1. **展示按问题映射的文档菜单并申请许可**：简要列出类别/标题及用途，例如 B 对应业务场景与脚手架探针、C 对应充能瞬间与实战复盘、D 对应协作痛点。使用宿主 `ask_question` 多选工具；不可用时在开场用紧凑快选卡。默认推荐 B/C/D，E 仅明确选择。
2. **仅获取用户授权正文**：用户选择类别（`--categories B,C,D`）或具体 token 后运行：

   ```bash
     python3 .agent/skills/career-discovery-interview/scripts/discover_feishu_docs.py \
       --mode fetch \
       --categories "<USER_AUTHORIZED_CATEGORIES>" \
       --tokens "<OPTIONAL_EXPLICIT_TOKENS>"
     ```

   把 `authorized_documents` 转化为具体且脱敏的访谈场景，例如串串/咖啡小游戏脚手架、晋江小说推广、小红书账号 SOP、第二大脑边界；不泄露第三方个人信息。用户不允许读取飞书文档时，转用 `sample_feishu_scenes.py` 或参考资料中的静态场景。

### 1.1 入口路由

- 无 `career-discovery/profile.md`：简短问候、说明仅本地隐私，确认已有计划与否。
  - 不确定/初次探索 → Mode B（6–10 轮）。
  - 已有计划/目标明确 → Mode A（5–8 轮）。
- 已有档案：根据当前 vN 假设问候，按开场意图分流。
  - 完成任务/两周周期/阶段变化 → Mode C（3–5 轮）。
  - 仅记录一个事件/边界/日期 → Mode D（1–2 轮）。
- **提前止损**：任一轮发现根本目标或每周时间底线与基地现行方向不可调和，跳过剩余诊断，3–4 轮内直达阶段 2 的 Path A。
- **开放延续优先**：默认轮数约束提问，不限制学生好奇心；学生继续展开或深入时，温和继续交流。

### 1.2 每轮格式硬约束

除单轮快选卡外，每条对话均须满足：

- 共情/回应不超过一个短句；问题正文不超过 60 个中文字符，恰好一个 `?` / `？`。可在问题下另列 2–3 个简短场景提示，每项不超过 12 个词，不塞入问句。
- 不在一轮混合两个诊断目标；禁止“顺便问一句”“顺便排个雷”“另外”“同时”“一方面…另一方面…”以及“哪部分是长板，哪部分是新挑战？”。
- 不向学生输出 RIASEC、Bandura、自我效能、Schein、职业锚、Keeney、MCDA、帕累托等术语。

### 1.3 各模式状态转换

各状态措辞见 [references/dialogue-and-copy-examples.md](./references/dialogue-and-copy-examples.md)。

#### Mode B：初探者，6–10 轮

1. `B1_ENTRY`：确认本地隐私，询问初探还是已有计划。
2. `B2_ENERGY`：一个近期沉浸/充能或畏难的具体瞬间（Ref 3 第四节第 1 项）。
3. `B3_SCENE_RESONANCE`：给出三个简短基地场景，轻量结合采样飞书主题和 Ref 1 第一节，识别直觉吸引点。
4. `B4_SCAFFOLD_PROBE`：对想做但畏难的方向，用“80% 模板 + AI 副驾”测试区分 Q2 潜能破冰与 Q4 直接规避（Ref 1 第二节第 2 项）。
5. `B5_BURNOUT_PROBE`：单独一轮探测 Q3 伪优势消耗——别人依赖你但你不想再做的熟练杂务（Ref 1 第二节第 4 项）。
6. `B6_QUICK_CARD`：目标取舍前，发一轮硬约束与反愿景快选卡（Ref 3 第二节 + Ref 2 第三节）。
7. `B7_ANCHOR_TRADEOFF`：探明根本收获（Ref 3 第一节）；目标超过 B6 小时预算时，用一次明确 A/B 两难（Ref 2 第一节），锁定一个主目标、一个协同产出及本阶段明确不做项。
8. `B8_PATH_CONFIRM`：确认独立 Path C、搭档 Path D 或考试暂停 Path B，并校验 14 天 MVP。

#### Mode A：目标明确者，5–8 轮

1. `A1_HYPOTHESIS`：确认本地隐私，询问当前想从基地得到的核心结果。
2. `A2_STRENGTH_OR_STRETCH`：用 2–3 个飞书真实场景，探测最充能的贡献点（Q1/Q2）。
3. `A3_BURNOUT_PROBE`：独立一轮识别应设防的高熟练、低意愿杂务（Q3）。
4. `A4_QUICK_CARD`：发一轮硬约束与反愿景快选卡。
5. `A5_BUDGETED_SYNTHESIS`：锁定首要锚点、一个协同动作、明确不做项和 Path A/B/C/D。

#### Mode C / D：回访校准

更新 `profile.md`（vN → vN+1）及 `evolution-log.md` 时遵循：

| 学生实战报告 | 状态变更 |
| :--- | :--- |
| 借脚手架尝试 Q2，感到充能/成功 | 将该项 Q2 晋升 Q1 核心优势，并在演化日志记录掌握证据 |
| 尝试假设目标/角色后强烈畏惧或感到无意义摩擦 | 移到 Q4 或反愿景红线；明确称为成功排险，而非失败 |
| 同伴不断把熟练但耗能的杂务交给本人 | 加入 Q3 伪优势防消耗区（≤15%），并在名片 Avoid 增加中性边界 |
| 期中考试、论文、比赛或短期负荷激增 | 仅更新 Weekly-Budget / Schedule-Blackout，或暂转 Path B；不改底层四象限和核心锚点 |

## 阶段 2：路径分流与必要告知

### 2.1 四路矩阵

| 路径 | 条件 | 本地产物 | 飞书主页动作 |
| :--- | :--- | :--- | :--- |
| Path A 止损 | 根本目标或时间底线与现行方向不可调和 | 简洁止损版 profile.md + evolution-log.md | 不发布；有旧 .card-link.json 时提醒 |
| Path B 静默窗口 | 方向契合，但考试/截止日期保护期或选择暂观望 | 含保护期和恢复条件的 profile.md + evolution-log.md | 不发布；有旧 .card-link.json 时提醒 |
| Path C 单人 MVP | 留下并偏好独立执行（AU / 独立标准课程） | profile.md + evolution-log.md | 仅学生明确要求时 |
| Path D 搭档 | 留下并寻求互补协作 | profile.md + evolution-log.md + partner-card.md | 本地编译；本次版本获批后才发布/更新 |

### 2.2 条件触发的治理告知

触发时写入 `profile.md` 第三节，并在总结中自然提及：

- 重视实习证明、凭证或正式背书：提示认证标准会随社区决议演进，部分草案可能尚无生效门槛；建议先向秘书处/成员代表核实当前生效书面决议。
- 选择 Path B 或有连续多周考试保护期：客观提示基地历史上有不活跃确认，未说明的沉默可能导致误移除；建议关注意愿确认通知，或按群惯例说明临时请假窗口。

## 阶段 3：产物编译与飞书主页发布

所有本地产物放入自动创建的 `career-discovery/`。**禁止编造未探测的 2×2 象限**；没有对话证据时写“本次未涉及/待后续实战观察”。

### 3.1 profile.md：覆盖为最新 vN

```markdown
# 个人自我洞察与多目标边界契约（私享活档案｜仅本人留存）

- **Profile-Version**: v<N>
- **Last-Updated**: YYYY-MM-DD
- **Session-Mode**: <模式 A / B / C / D>
- **Current-Path**: <路径 A：体面止损退出 | 路径 B：阶段性静默观察 | 路径 C：单兵闭环微实验 | 路径 D：互补协作找搭档>

## 一、能力-意愿四象限快照
- **核心优势区（高意愿 × 高熟练）**：<具体表现，或“本次未涉及/待后续实战观察”>
- **潜能破冰区（高意愿 × 待搭脚手架）**：<具体想试方向与低门槛切口，或“本次未涉及/待后续实战观察”>
- **伪优势防消耗区（低意愿 × 高熟练，严控 ≤15% 精力）**：<需设防的工具人事项，或“本次未涉及/待后续实战观察”>
- **直接规避区（低意愿 × 低熟练）**：<直接借 AI 兜底或交由互补搭档的事项，或“本次未涉及/待后续实战观察”>

## 二、核心锚点与时间红线
- **最不可妥协的根本收获（1–2 项）**：...
- **反愿景时间红线（绝不投入时间的 2–3 条底线）**：
  1. ...
  2. ...

## 三、硬约束与多目标精力配置
- **客观硬约束**：每周净可投入 `X` 小时｜时间形态（整块/碎片）：`...`｜近期静默保护期：`...`｜模糊度偏好：`...`
- **保底主目标（冲突时无条件优先）**：...
- **一石二鸟协同设计**：...
- **本阶段显式放弃项（防 FOMO 清单）**：...
- **基地方向契合度与治理实情提示**：...

## 四、未来 14 天行动假设（2-Week MVP）
- **本轮假设 / 阶段安排**：...
- **最小验证动作（预算内可闭环）**：...
- **第 14 天继续 / 调整 / 止损信号**：...
```

### 3.2 evolution-log.md：v1 创建，v2+ 只追加

```markdown
## v<N>｜YYYY-MM-DD（<模式 A/B 初始建档 | 模式 C 实战复盘 | 模式 D 即时微更新>）
- **触发背景 / 具体实训事件**：...
- **认知验证与反差（旧假设 → 新发现）**：...
- **本次档案具体变更**：...
```

### 3.3 partner-card.md 与飞书富主页（Path D）

1. **先脱敏 Avoid**：删除私人抱怨、同伴不满及敏感动机，改写为中性任务范围边界；参考 [脱敏示例](./references/dialogue-and-copy-examples.md)。
2. **编写名片**：保留编译器要求的三个精确标题 `## 一句话看懂我们怎么搭伙`、`## 协作接口`、`## 近期想试的 2 周小实验`。

```markdown
## 一句话看懂我们怎么搭伙
<2–3 句自然平实的搭伙切口说明>

---

## 协作接口
- **Offer（我来兜底的事）**：...
- **Avoid（我不碰的边界）**：<中性脱敏表述>
- **Seek（想找的同路人）**：...
- **Weekly-Budget（投入节奏）**：`X` 小时/周
- **Schedule-Blackout（出没时段与静默窗）**：...

---

## 近期想试的 2 周小实验
<2–3 段真诚平实的小实验与分工邀约>

---

## 动态脉冲（可选｜供同伴 AI 巡检与搭伙撮合）
- **Progress & Playbooks（近期进展与可复用经验）**：<可选；暂未跑通可留空或省略本节>
- **Active-Blockers（当前活跃困惑）**：<可选；建议格式 `[B-YYYYMMDD-01｜OPEN] 具体卡点`，无卡点可省略>

---
Generated-At: YYYY-MM-DD
Schema-Version: qt-partner-card/v1.1
```

3. **编译、主页发布与索引同步共用一次审批（publish_partner_card.py）**：
   - **每次首次发布、原位更新或补登记均适用**。按前述审批要求先展示本次公开文案与变更，再用 `ask_question` 或普通文字提出一个简短确认问题，一次覆盖两个动作，避免拆成连续两轮：
     1. 为个人 Bento 主页启用链接阅读权限 `anyone_readable`，自动后备为 `tenant_readable`。
     2. 向量潮公共成员索引 `W90qdp8azogcCZxCNGfcEEWonuc`（https://vcnrx885ykp1.feishu.cn/docx/W90qdp8azogcCZxCNGfcEEWonuc）同步精简摘要，供同伴及 peer-buddy-matcher 寻找互补伙伴。默认推荐两项一起；不得静默同步。仅批准主页时，不传 `--registry-doc` / `--confirm-registry`。
   - 根据学生特点写有表现力、非表单式 `--headline` / `--subheadline`（参考文案示例），纳入审批草稿；批准后在一次调用中执行获批动作。主页和索引写入**不是原子事务**。

     ```bash
     python3 .agent/skills/career-discovery-interview/scripts/publish_partner_card.py \
       --card career-discovery/partner-card.md \
       --state career-discovery/.card-link.json \
       --title "互补搭档协作名片" \
       --headline "<个性化修辞主标题>" \
       --subheadline "<个性化副标题>" \
       --share anyone_readable \
       --confirm-share \
       --registry-doc W90qdp8azogcCZxCNGfcEEWonuc \
       --confirm-registry
     ```

   - 已发布名片仅补索引时，经批准运行 `sync_public_index.py --mode upsert --registry-doc W90qdp8azogcCZxCNGfcEEWonuc --card career-discovery/partner-card.md --state career-discovery/.card-link.json --confirm-registry`。每位学生仅占一个原子 `<callout>` 块，通过 `block_replace` 更新。
   - **脚本产物**：生成 `career-discovery/partner-card.html` Bento 主页及 `partner-card.xml`（顶部可点击 `<cite type="user"/>` 一键私聊、内嵌 `<html5-block>` Bento 主页、底部两列 `<grid>` 检索摘要）；首次创建飞书文档，v2+ 按 `feishu_doc_id` 原位覆盖以保持签名 URL，返回 `feishu_bio` / `manual_feishu_bio_required`。
   - **认证过期**：报告 lark-cli token/认证错误时，引导或运行 `lark-cli auth login --recommend`，重试一次；未安装 lark-cli 时交付本地 `partner-card.md` 路径。
4. **可复制签名、必需操作指引与双端核验**：
   - 提供 2–3 条有表现力、自然或带文学感的飞书签名短句；不加“长板:xxx｜寻:xxx”等表单标签，不写每周小时。每条“一句话简介 + 固定云文档链接”放在独立单行代码块，避免只复制裸 URL。
   - 脚本返回 `manual_feishu_bio_required == true` 或 `bare_url_only == true` 时，醒目提醒：「⚠️ 还差最后手动一步（约 10 秒）：飞书不支持 AI 自动修改个人资料，请挑上面任意一整行复制后粘贴进飞书个人签名」。飞书没有自动修改个人签名的用户 API。提供两端路径：
     - 电脑：左上角个人头像 → 再点头像/姓名打开个人名片 → 姓名下“添加个人签名 / 编辑签名” → 粘贴整行文案和链接 → 回车保存。
     - 手机：左上角个人头像 → 再点头像进入个人主页 → 编辑资料 → 个性签名 → 粘贴整行并保存。
   - 邀请：「贴好后回一句『挂好了』（想顺手看看现在谁和你互补，可以直接回『挂好了，顺便帮我找找互补搭档』），我帮你核对双端状态并按需匹配同路人！」
   - 用户确认贴好或要求检查时运行：

     ```bash
       python3 .agent/skills/career-discovery-interview/scripts/sync_public_index.py \
         --mode verify \
         --registry-doc W90qdp8azogcCZxCNGfcEEWonuc \
         --state career-discovery/.card-link.json
       ```

   - 核实 `fully_synced == true`；否则轻量指出签名未保存、仅裸链接缺少简介，或索引尚需补登记。
5. **核验后交接，从名片走向真实协作**：Path D 完成，尤其 `verify` 确认 `fully_synced` 后，帮助学生使用已安装的配套技能：
   - 明确要求找搭档时，立即启用 `peer-buddy-matcher` Layer 0 全量扫描同一公共索引；最多给出 3 条高置信 Supply/Demand 线索、Bento 链接与可复制私聊开场白，不自动发送私信。
   - 只回复“挂好了”时，先确认双端同步，再用一个低压力问题邀请扫描：「飞书简介和公共索引两边都已生效！要不要我现在顺手用 `peer-buddy-matcher` 帮你扫一眼公共索引里有没有互补搭档（只给你列匹配理由和私聊破冰草稿，绝不会自动发消息）？」
   - 留下三行日常唤醒卡：
     - 找搭档：「帮我看看公共索引里有没有互补搭档」→ peer-buddy-matcher。
     - 记进展/超过一天卡点：「记一下今天的进展/卡点」→ cit-reflection，并自动静默巡检新搭档。
     - 群消息转待办：「帮我拉一下飞书消息」→ feishu-workflows。

## 阶段 4：收尾检查

最终总结前核对：

- [ ] 未探测象限写“本次未涉及/待后续实战观察”，不猜测特质。
- [ ] 演化日志只追加新 vN，没有覆盖 v1 至 vN-1。
- [ ] 每次名片外部写入都取得对本次文案、目标和可见范围的明确批准；待审批时交付本地草稿，不发布，也不强求发布成功回执。
- [ ] Path D 已获批并发布时：Avoid 无原始私人抱怨；发布脚本返回 `status: "ok"`；公共索引仅在本人明确同意后登记；每条签名用单行“文案 + URL”代码块，无表单标签及每周小时；回复包含手动粘贴签名提醒、电脑/手机路径，以及“挂好了，顺便帮我找找互补搭档”的核验和匹配交接。
