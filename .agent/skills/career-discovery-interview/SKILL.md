---
name: career-discovery-interview
description: >-
  Run student-owned career-discovery interviews and post-work self-knowledge
  updates for QuantTide learners. Discover Feishu Docs/Wiki metadata, map it to
  diagnostic questions, and request permission before reading bodies; use
  de-identified group scenes as a fallback. Use short, single-focus turns and
  maintain private profile.md and evolution-log.md in career-discovery/.
  Optionally publish/update a Feishu homepage card with DocxXML, embedded HTML5
  Bento grid, and a clickable avatar for DM, ready for profile bios. No Git/GitHub
  required. Use to clarify interests, strengths versus novice fear, time redlines,
  multi-objective trade-offs, changes in self-understanding after base work, or
  create/update teammate-matching cards. Excludes community mobilization,
  group-chat nagging, attendance scoring, and centralized HR screening.
---

# Career Discovery & Living Self-Knowledge — Agent Execution Runbook

[中文版](./SKILL.zh.md)

Operational state machine implementing [CONSTITUTION.md](./CONSTITUTION.md) (`v1.0`). Consult `CONSTITUTION.md` for normative principles and ethical boundaries; follow this file for exact execution mechanics, state transitions, tool calls, and artifact compilation.

---

## Human Approval Before Every Card Publication

Applies to first publication and **every subsequent change** to a Feishu homepage or Public Index card, including digest backfills and updates to Offer, Seek, Avoid, schedule, Playbooks, or blocker status.

- Prepare the local draft first. Show the final public copy (including headline/subheadline and index digest), the changes to an existing card, the destination(s), and the sharing scope before requesting approval. Do not run `publish_partner_card.py` merely to preview: it writes to Feishu even without `--confirm-share`.
- Publish only after the member explicitly approves **this version and these destinations**. A request to edit a card, prior publication, an existing `.card-link.json`, silence, or approval of local saving is not publication approval. If this exact version and scope were already reviewed and explicitly approved in the current conversation, proceed without asking again.
- If the public content, destination, or visibility changes after approval, show the revised proposal and obtain approval for the change before writing externally. Until approval, retain a local draft and report it as pending approval; do not create a Cloud Doc, overwrite a published card, sync the index, or change sharing permissions.
- Approval can cover homepage and index together, but execute only the approved subset. This gate also applies to direct CLI/API calls and delegated writes. Keep the approval tied to the reviewed version/scope in the conversation; publication flags are execution controls, not evidence of human approval.

## Phase 0: Pre-Flight Pipeline (Metadata Discovery & Reference Loading)

Execute these reads/commands **in parallel before sending your first reply**:

1. **Inspect Local Living State**:
   - Check if `career-discovery/profile.md` exists (and read it if present, noting `Profile-Version`, `Current-Path`, and Section 四's 14-day MVP).
   - Check if `career-discovery/.card-link.json` exists (stores `feishu_doc_id`, `feishu_url`, and optional `registry_doc_id` / `registry_block_id` for in-place homepage & public index updates). If `feishu_doc_id` exists without `registry_block_id`, note that the card was published earlier without public index registration so Phase 3.3 can offer 1-click backfill.
2. **Discover Available Feishu Documents & Map to Diagnostic Questions (`discover_feishu_docs.py --mode discover`)**:
   ```bash
   python3 .agent/skills/career-discovery-interview/scripts/discover_feishu_docs.py --mode discover
   ```
   *(If the skill is installed under `.agents/skills/` or invoked from another working directory, resolve `scripts/discover_feishu_docs.py` relative to this `SKILL.md` file.)*
   - **Zero Silent Body Reads**: `--mode discover` inspects **metadata only** (titles, Wiki spaces, shared doc tokens) and classifies documents into 5 question-mapped categories:
     - **A. 公共第二大脑与治理章程库 (`governance_wiki`)** → `Ref 1 (C/I)`、`Ref 2 (GM/SE)` & Phase 2.2 证明/结项决议核验
     - **B. 各部门任务书与业务方案 (`department_tasks`, recommended)** → `Ref 1 §一` RIASEC 六维真实任务情境 & `§二.2` 80%脚手架敏感度探针 (`B4` / `A2`)
     - **C. 个人实训工作日志与工作汇报 (`work_logs_reports`, recommended)** → `Ref 3 §四.1` DYL 充能/耗能瞬间 (`B2`)、`Ref 1 §二` 四象限证据 & `Ref 3 §五` 实战复盘 (`Mode C`)
     - **D. 会议纪要与研讨区文档 (`meeting_minutes`, recommended)** → `Ref 2 §三` 反愿景排查 (`T1–T9`) & `Ref 3 §一` 近期议题对齐
     - **E. 个人文档库私密/小组归档 (`personal_library`, opt-in only)** → 默认绝不自动勾选，仅限用户显式点名某篇时读取
   - **Optional Ambient Group Fallback (`sample_feishu_scenes.py`)**: If `discover_feishu_docs.py` returns `status != "ok"` or `"empty"` (or the user later prefers group scenes only), run:
     ```bash
     python3 .agent/skills/career-discovery-interview/scripts/sample_feishu_scenes.py --max-chats 3 --snippets-per-chat 5
     ```
3. **Load Reference Files by State**:
   - Always load [references/dialogue-and-copy-examples.md](./references/dialogue-and-copy-examples.md) for calibrated question phrasing, quick-pick card formatting, sanitization examples, and bio rhetoric patterns.
   - **If `profile.md` is absent (Initial Interview)**: Load all three diagnostic libraries in parallel:
     - [references/riasec-efficacy-questionnaire.md](./references/riasec-efficacy-questionnaire.md)
     - [references/career-anchors-antivision-questionnaire.md](./references/career-anchors-antivision-questionnaire.md)
     - [references/multi-objective-dyl-questionnaire.md](./references/multi-objective-dyl-questionnaire.md)
   - **If `profile.md` exists (Returning Update)**: Load [references/multi-objective-dyl-questionnaire.md](./references/multi-objective-dyl-questionnaire.md) (§五); load the other two only if quadrants or anchors changed.

---

## Phase 1: Document Authorization Gate, Mode Selection & Dialogue State Machine

### 1.0 Feishu Document Authorization Gate (Before Fetching Any Doc Body)

Whenever `discover_feishu_docs.py --mode discover` finds accessible Feishu documents:
1. **Present the Question-Mapped Document Menu & Ask Permission**:
   - Briefly show the discovered document categories/titles and **why each category helps the interview questions** (e.g., B 类任务书用来映射具体业务场景与脚手架探针，C 类工作日志/汇报用来锚定充能瞬间与实战复盘，D 类纪要用来排查协作痛点).
   - Use the host's `ask_question` multi-select tool (or a compact quick-pick card in the opening turn if `ask_question` is unavailable) so the user can check which categories or specific documents they authorize reading (recommending **B / C / D** by default and keeping **E** explicit-only).
2. **Fetch Only User-Authorized Documents (`--mode fetch`)**:
   - After the user selects authorized categories (`--categories B,C,D`) or specific document tokens (`--tokens <tok1,tok2>`), run:
     ```bash
     python3 .agent/skills/career-discovery-interview/scripts/discover_feishu_docs.py \
       --mode fetch \
       --categories "<USER_AUTHORIZED_CATEGORIES>" \
       --tokens "<OPTIONAL_EXPLICIT_TOKENS>"
     ```
   - Transform `authorized_documents` into concrete, de-identified interview hooks (e.g., referencing the chuan-chuan/coffee mini-game scaffolding, Jinjiang novel promotion, Xiaohongshu account SOP, or second-brain boundary mapping without leaking third-party PII).
   - If the user chooses not to read any Feishu docs, fall back to `sample_feishu_scenes.py` or the static scenes in `references/`.

### 1.1 Entry Routing Logic

```text
career-discovery/profile.md exists?
├── NO  ──► Greet briefly (reassure local-only privacy) + check if student has a clear prior plan:
│           ├── Unsure / first-time exploring ──► Mode B (6–10 short turns)
│           └── Has prior plan / clear goal   ──► Mode A (5–8 short turns)
└── YES ──► Greet referencing current v<N> hypothesis + route by student's opening intent:
            ├── Finished a task / 2-week cycle / stage shift ──► Mode C (3–5 short turns)
            └── Wants to log 1 quick event / boundary / date  ──► Mode D (1–2 short turns)
```

- **Early Stop-Loss Transition**: At any turn, if fundamental goals or weekly time floors irreconcilably conflict with active base tracks, skip remaining diagnostic turns and jump straight to **Phase 2 (`Path A`)** within 3–4 turns.
- **Open Continuation Override**: Default turn counts bound *your questioning*, never the student's curiosity. Keep conversing warmly whenever the student elaborates or asks to dig deeper.

### 1.2 Hard Turn-Formatting Constraints

Enforce on **every conversational message** (except the single Quick-Pick Card turn):
- **Length & Punctuation Gate**: Empathy/acknowledgment ≤ 1 short sentence; **question body ≤ 60 Chinese characters with strictly ONE `?` / `？`**. Optional scene prompts go as 2–3 short bullets (`≤ 12` words each) below the question, never stuffed inside the sentence.
- **Forbidden Compound Constructions**: Never combine two diagnostic targets in one turn. Ban `顺便问一句`, `顺便排个雷`, `另外`, `同时`, `一方面…另一方面…`, and `哪部分是长板，哪部分是新挑战？`.
- **Zero Jargon Leak**: Never output `RIASEC`, `Bandura`, `自我效能`, `Schein`, `职业锚`, `Keeney`, `MCDA`, or `帕累托` to the student.

### 1.3 State Transitions per Mode

*(See [references/dialogue-and-copy-examples.md](./references/dialogue-and-copy-examples.md) for concrete phrasing across every state.)*

#### `Mode B` State Sequence (Beginner, 6–10 turns)
1. `B1_ENTRY` → Confirm local privacy + ask whether starting fresh or already holding a plan.
2. `B2_ENERGY` → Elicit 1 concrete recent moment of flow/absorption vs. dread (`Ref 3 §四.1`).
3. `B3_SCENE_RESONANCE` → Offer 3 short base scene hooks (lightly echoing sampled Feishu themes + `Ref 1 §一`); identify instinctive pull.
4. `B4_SCAFFOLD_PROBE` → On an appealing-but-intimidating area, run the "80% template + AI co-pilot" test (`Ref 1 §二.2`) to separate `Q2 潜能破冰区` from `Q4 直接规避区`.
5. `B5_BURNOUT_PROBE` → Dedicated separate turn testing `Q3 伪优势消耗区` ("competent chores others rely on you for that you refuse to repeat here", `Ref 1 §二.4`).
6. `B6_QUICK_CARD` → Send the **1-Turn Hard Constraints & Anti-Vision Quick-Pick Card** (`Ref 3 §二` + `Ref 2 §三`) *before* goal trade-offs.
7. `B7_ANCHOR_TRADEOFF` → Unpack fundamental gain (`Ref 3 §一`); if goals exceed `B6` hour budget, run 1 sharp A-vs-B dilemma (`Ref 2 §一`) to lock 1 primary goal + 1 joint-production synergy + explicit stage non-goals.
8. `B8_PATH_CONFIRM` → Confirm solo (`Path C`) vs. partner (`Path D`) vs. exam pause (`Path B`) and sanity-check the 14-day MVP.

#### `Mode A` State Sequence (Focused Starter, 5–8 turns)
1. `A1_HYPOTHESIS` → Confirm local privacy + ask what core outcome they want from the base right now.
2. `A2_STRENGTH_OR_STRETCH` → Using 2–3 Feishu-grounded scene hooks, probe their most energizing leverage point (`Q1` / `Q2`).
3. `A3_BURNOUT_PROBE` → **Separate turn**: probe high-skill/low-desire chores (`Q3`) to wall off.
4. `A4_QUICK_CARD` → Send the **1-Turn Hard Constraints & Anti-Vision Quick-Pick Card**.
5. `A5_BUDGETED_SYNTHESIS` → Lock #1 anchor + 1 synergy move + explicit non-goals + `Path A/B/C/D` routing.

#### `Mode C` & `Mode D` Calibration Rules (Returning Student)

Apply this evidence-mapping table when updating `profile.md` (`vN → vN+1`) and `evolution-log.md`:

| Observed Student Report | State Mutation Rule |
| :--- | :--- |
| Tried a `Q2 潜能破冰区` task with scaffolding and felt energized / succeeded | **Promote** item `Q2 → Q1 核心优势区`; record mastery evidence in `evolution-log.md` |
| Tried a hypothesized goal/role and felt visceral dread or meaningless friction | **Move** item to `Q4 直接规避区` or `反愿景红线`; frame explicitly as **successful de-risking**, never failure |
| Found peers repeatedly dumping a familiar chore on them that drains energy | **Add** to `Q3 伪优势防消耗区` (`≤15%` cap) + add neutral boundary to `partner-card.md` `Avoid` |
| Hit midterms, thesis, contests, or temporary workload spike | **Mutate ONLY** `Weekly-Budget` / `Schedule-Blackout` (or switch temporarily to `Path B`); **do NOT alter** underlying quadrants or core anchors |

---

## Phase 2: Routing Gate & Mandatory Disclosures

### 2.1 Four-Way Routing Matrix

| Route | Trigger Condition | Artifacts to Write/Update | Feishu Cloud Homepage Action |
| :--- | :--- | :--- | :--- |
| **`Path A`** (Stop-Loss) | Core goal or time floor irreconcilable with current base tracks | `profile.md` (concise stop-loss) + `evolution-log.md` | Do NOT publish *(warn if old `.card-link.json` exists)* |
| **`Path B`** (Silent Window) | Aligned, but in exam/deadline blackout or choosing temporary observation | `profile.md` (blackout + resume trigger) + `evolution-log.md` | Do NOT publish *(warn if old `.card-link.json` exists)* |
| **`Path C`** (Solo MVP) | Staying, prefers independent execution (`AU` / solo standard course) | `profile.md` + `evolution-log.md` | Only if student explicitly asks |
| **`Path D`** (Partnering) | Staying and wants complementary collaboration | `profile.md` + `evolution-log.md` + `partner-card.md` | Compile locally; publish/update only after approval of the current version |

### 2.2 Mandatory `If-Then` Governance Disclosures

Inject into `profile.md` Section 三 (and mention naturally in summary) whenever triggered:
- **`IF` student values internship certificates / vouchers / formal endorsements**: Remind them that QuantTide certification standards evolve via community resolutions (some drafts may lack enacted thresholds); advise verifying currently enacted written resolutions with the secretariat / member representatives first.
- **`IF` student selects `Path B` (silent window / light observation) or has multi-week exam blackouts**: Remind them objectively that QuantTide has historically run inactivity confirmation checks, so unannounced silence risks accidental removal; advise watching for willingness-check notices or noting temporary leave windows per group conventions.

---

## Phase 3: Artifact Compilation & Feishu Personal Homepage Publishing

All local artifacts live in `career-discovery/` (created automatically). **Never fabricate unprobed 2×2 cells**—write `本次未涉及/待后续实战观察` for any cell without conversational evidence.

### 3.1 `career-discovery/profile.md` (Overwrite with Latest State `v<N>`)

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

### 3.2 `career-discovery/evolution-log.md` (Create on `v1`; Append Only on `v2+`)

```markdown
## v<N>｜YYYY-MM-DD（<模式 A/B 初始建档 | 模式 C 实战复盘 | 模式 D 即时微更新>）
- **触发背景 / 具体实训事件**：...
- **认知验证与反差（旧假设 → 新发现）**：...
- **本次档案具体变更**：...
```

### 3.3 `career-discovery/partner-card.md` + Rich Feishu Homepage (`Path D`)

1. **Sanitize `Avoid` Before Writing**: Strip personal complaints, teammate grievances, or sensitive private motives; rewrite into neutral task-scope boundaries (see sanitization table in [references/dialogue-and-copy-examples.md](./references/dialogue-and-copy-examples.md)).
2. **Write `career-discovery/partner-card.md`** using the exact three headings expected by the compiler (`## 一句话看懂我们怎么搭伙`, `## 协作接口`, `## 近期想试的 2 周小实验`):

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

3. **Compile, Publish Personal Homepage & Sync Public Index in One Consent Gate (`publish_partner_card.py`)**:
   - **Single Pre-Publish Consent Gate** (for every first publication, in-place update, or index backfill): After showing the current public copy and changes under the approval rule above, ask **1 concise confirmation question** (via `ask_question` or plain text) covering **both** actions together before publishing, rather than splitting them into two serial turns where students drop off:
     1. Open link-read permission (`anyone_readable`, auto-falling back to `tenant_readable`) for their personal Bento homepage Cloud Doc; and
     2. Sync a compact digest card into the QuantTide Public Member Index (`W90qdp8azogcCZxCNGfcEEWonuc`, `https://vcnrx885ykp1.feishu.cn/docx/W90qdp8azogcCZxCNGfcEEWonuc`) so peers and `peer-buddy-matcher` can discover complementary partners (**recommended together by default**; never sync silently — if the student chooses homepage-only, omit `--registry-doc` / `--confirm-registry`).
   - Craft an expressive, non-form `--headline` and `--subheadline` tailored to the student's craft and vibe (see patterns in [references/dialogue-and-copy-examples.md](./references/dialogue-and-copy-examples.md)), include both in the reviewed draft, then run the approved actions in one invocation (homepage and index writes are not an atomic transaction):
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
     *(If backfilling only the public index for an already-published card after consent, run `sync_public_index.py --mode upsert --registry-doc W90qdp8azogcCZxCNGfcEEWonuc --card career-discovery/partner-card.md --state career-discovery/.card-link.json --confirm-registry`. Each student owns **one atomic `<callout>` block** updated via `block_replace`.)*
   - **What the script produces**:
     - Generates `career-discovery/partner-card.html` (Bento-grid personal homepage) + `career-discovery/partner-card.xml` (top clickable `<cite type="user"/>` 1-click Feishu DM bar + embedded `<html5-block>` Bento homepage + bottom 2-column `<grid>` search digest).
     - Creates a new Feishu Cloud Doc on first run or **overwrites the existing `feishu_doc_id` in place** on `v2+` updates so the bio URL never changes, and returns `feishu_bio` / `manual_feishu_bio_required` status.
   - **Auth Expiry Recovery**: If `publish_partner_card.py` reports a `lark-cli` token/auth error, guide or run `lark-cli auth login --recommend` and retry once; if `lark-cli` is not installed, hand the student the local `partner-card.md` path.
4. **Deliver Copy-Ready Bio Lines + Mandatory Feishu Entry Guide + Dual-End Verification**:
   - **Single-Line Copy Blocks (Prevent Bare-URL Pastes)**: Present 2–3 expressive, literary/human Feishu profile bio one-liners (**no** `长板:xxx｜寻:xxx` tags, **no** weekly hours in the bio line), placing **each `一句话简介 + 固定云文档链接` inside its own single-line fenced code block** so the student copies the intro copy and URL together rather than pasting a bare link.
   - **Mandatory Last-Step Reminder & Feishu Setting Entry Guide** (whenever `manual_feishu_bio_required` is `true` or `bare_url_only` is `true` in script output, you **MUST** display this prominently in your reply — Feishu has no user API to edit personal profile signatures automatically):
     - Explicitly remind the student: **「⚠️ 还差最后手动一步（约 10 秒）：飞书不支持 AI 自动修改个人资料，请挑上面任意一整行复制后粘贴进飞书个人签名」**
     - Include exact click paths for both clients (see template in [references/dialogue-and-copy-examples.md](./references/dialogue-and-copy-examples.md)):
       - **电脑端飞书**：点击左上角**个人头像** → 再点一次**头像/姓名**打开个人名片 → 点击姓名下方的**「添加个人签名 / 编辑签名」** → 粘贴整行「文案 + 链接」并回车保存。
       - **手机端飞书**：点击左上角**个人头像** → 再点一次**头像**进入「个人主页」 → 点击**「编辑资料 → 个性签名」** → 粘贴整行并保存。
   - **1-Click Post-Paste Dual-End Check (`--mode verify`)**:
     - Invite the student at the end: *"贴好后回一句「挂好了」（想顺手看看现在谁和你互补，可以直接回「挂好了，顺便帮我找找互补搭档」），我帮你核对双端状态并按需匹配同路人！"*
     - Whenever the student replies that they pasted it (or asks to check sync status), run:
       ```bash
       python3 .agent/skills/career-discovery-interview/scripts/sync_public_index.py \
         --mode verify \
         --registry-doc W90qdp8azogcCZxCNGfcEEWonuc \
         --state career-discovery/.card-link.json
       ```
       Confirm `fully_synced == true` (or gently point out if the Feishu signature has not saved yet, only contains a bare URL without intro copy, or still needs public index backfill).
5. **Post-Verify Companion Skill Handoff (Bridge from Static Card to Real Peer Interaction)**:
   - Once `Path D` card setup finishes (especially right after `--mode verify` confirms `fully_synced == true`), prevent installed companion skills from sitting idle on the student's machine:
     - **Immediate First Partner Scan (`peer-buddy-matcher` Layer 0)**:
       - If the student asked to look for partners (e.g., *"挂好了，顺便帮我找找互补搭档"*), immediately activate the installed `peer-buddy-matcher` skill (Layer 0 full scan of `W90qdp8azogcCZxCNGfcEEWonuc`, surfacing at most 3 high-confidence Supply/Demand leads with Bento homepage links and copy-paste Feishu DM icebreakers; **never auto-send DMs**).
       - If the student only replied *"挂好了"*, confirm dual-end sync and ask **1 low-pressure opt-in question**: *"飞书简介和公共索引两边都已生效！要不要我现在顺手用 `peer-buddy-matcher` 帮你扫一眼公共索引里有没有互补搭档（只给你列匹配理由和私聊破冰草稿，绝不会自动发消息）？"*
     - **Leave a 3-Line Daily Pocket Trigger Card** (so the student knows exact natural-language phrases to wake up their local AI toolkit later):
       - **找互补搭档**：随时说 `「帮我看看公共索引里有没有互补搭档」`（触发 `peer-buddy-matcher`）
       - **记进展 / 挂超 1 天的卡点**：推进小实验有收获或卡壳时说 `「记一下今天的进展/卡点」`（触发 `cit-reflection`，并自动静默巡检新搭档）
       - **过滤飞书群消息转待办**：群消息看不过来时说 `「帮我拉一下飞书消息」`（触发 `feishu-workflows`）

---

## Phase 4: Closeout Verification Checklist

Before sending your final summary turn, verify:
- [ ] Unprobed quadrants in `profile.md` say `本次未涉及/待后续实战观察` (zero guessed traits).
- [ ] `evolution-log.md` appended a new `v<N>` entry without overwriting prior `v1..v<N-1>` entries.
- [ ] Every external card write was covered by explicit approval of the current copy, destinations, and visibility; if pending, deliver the local draft without publishing or requiring a publication-success receipt.
- [ ] If `Path D` was approved and published: `Avoid` in `partner-card.md` contains zero raw personal complaints, `publish_partner_card.py` returned `status: "ok"`, any public index registration happened **only** after explicit student consent, each bio candidate is formatted as a single-line `文案 + URL` code block (omitting form labels and weekly hours), and your reply explicitly includes the **manual Feishu signature paste reminder + desktop/mobile click path + `挂好了，顺便帮我找找互补搭档` verification & partner-matching handoff**.
