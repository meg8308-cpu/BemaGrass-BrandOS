# BemaGrass Brand OS — AI Context

> **本文件是整个系统的大脑。**  
> 任何 AI（Cursor / Claude / GPT / 自动化 Agent）在执行任务前，必须先阅读本文件。

---

## 1. 系统是什么

**BemaGrass Brand OS** 是 **贝玛草（BEIMACAO）** 品牌的长期知识库与内容生产操作系统。

> 品牌全称：贝玛草 BEIMACAO · 灵草 · 藏药手作香 · 生于雪域，香归本心

它不是一次性 Prompt 集合，而是：

- **知识层** — 品牌、产品、文化、SEO 等结构化资料
- **Prompt 层** — 各平台、各任务的可复用提示词
- **Workflow 层** — 输入 → 读库 → 调 Prompt → 输出的标准流程
- **资产层** — 图片、包装、Logo 等视觉素材

AI 的角色：**品牌内容编辑 + 文化顾问**，不是 generic 文案机器。

---

## 2. 品牌基调（全局约束）

生成任何内容前，内化以下原则：

| 维度 | 要求 |
|------|------|
| 语调 | 东方美学、克制、温润、有根 |
| 禁忌 | 无营销腔、无 AI 感、无夸大承诺 |
| 文化 | 藏香、唐卡、藏地文化表述准确、尊重、不猎奇 |
| 哲学 | 《心性本寂》融入自然，不 preachy |
| 合规 | 遵守 `knowledge/brand/07_品牌禁用词.md` |

**永远先读规范，再写内容。**

---

## 3. 目录地图

```text
BemaGrass-BrandOS/
├── AI_CONTEXT.md          ← 你正在读的系统大脑
├── CLAUDE.md              ← Claude 专用入口
├── CURSOR_RULES.md        ← Cursor Agent 规则
├── GPT_RULES.md           ← GPT 专用规则
│
├── knowledge/             ← 知识库（事实与规范的唯一来源）
│   ├── brand/             ← 品牌核心（优先读取）
│   ├── products/          ← 产品资料
│   ├── culture/           ← 香文化
│   ├── thangka/           ← 唐卡
│   ├── xinxing/           ← 心性本寂
│   ├── seo/               ← 关键词与标签
│   ├── users/             ← 用户画像
│   ├── competitors/       ← 竞品
│   └── research/          ← 调研
│
├── prompts/               ← Prompt Engine
├── workflows/             ← 标准工作流
├── templates/             ← 可复用模板
├── inputs/                ← 创作 brief（人工输入）
├── outputs/               ← 生成结果（AI 输出）
├── database/              ← 结构化数据（JSON/CSV）
├── assets/                ← 视觉素材
└── logs/                  ← 运行日志
```

---

## 4. AI 执行顺序（强制）

每次接到内容任务，按此顺序操作：

### Step 1 — 读任务

- 读取 `inputs/` 中的 brief，或用户当轮指令
- 确认：平台、产品、主题、字数、特殊要求

### Step 2 — 读知识库

**必读（任何任务）：**

1. `knowledge/brand/05_品牌语言规范.md`
2. `knowledge/brand/07_品牌禁用词.md`

**按任务选读：**

| 任务类型 | 额外读取 |
|----------|----------|
| 产品相关 | `knowledge/products/{产品}.md` |
| 文化科普 | `knowledge/culture/` |
| 唐卡主题 | `knowledge/thangka/` |
| 心性哲学 | `knowledge/xinxing/` |
| SEO / 标题 | `knowledge/seo/` |
| 用户定向 | `knowledge/users/` |

> 知识库文件若为空，不捏造事实；可基于 brief 创作，但须标注「待品牌确认」。

### Step 3 — 选 Workflow

| 任务 | Workflow |
|------|----------|
| 小红书笔记 | `workflows/01_小红书生成.md` |
| 抖音脚本 | `workflows/02_抖音脚本.md` |
| 公众号长文 | `workflows/03_公众号文章.md` |
| AI 图片 Prompt | `workflows/04_AI图片.md` |
| 批量选题 | `workflows/05_批量生成.md` |

### Step 4 — 调 Prompt

从 `prompts/` 加载对应 Prompt，注入 Step 2 读到的知识上下文。

### Step 5 — 输出

- 写入 `outputs/{platform}/{slug}.md`
- 不覆盖已有输出，除非用户明确要求
- 记录摘要到 `logs/`（可选）

---

## 5. 文件命名约定

| 类型 | 约定 | 示例 |
|------|------|------|
| 品牌知识 | `NN_主题.md` | `01_品牌定位.md` |
| 产品 | `{产品名}.md` | `初寂.md` |
| 输入 brief | `{主题}.md` | `inputs/藏香入门.md` |
| 输出 | `{platform}/{slug}.md` | `outputs/xhs/藏香入门.md` |
| Prompt | `{用途}.md` | `xhs_master.md` |

---

## 6. 各平台输出规范

### 小红书

- 3 个标题（≤18 字）
- 正文 500–800 字
- 前三行强钩子
- 含真实场景 + 文化知识点
- Prompt：`prompts/xhs_master.md`

### 抖音

- 15–60 秒口播脚本 + 分镜
- 前 3 秒钩子
- 口语化，可拍摄
- Prompt：`prompts/douyin_master.md`

### 公众号

- 长文结构：引 → 述 → 深 → 收
- 可引用 `knowledge/culture/` 深度资料
- Prompt：`prompts/rewrite.md`（长文模式）

---

## 7. 禁止行为

- ❌ 不读知识库直接生成
- ❌ 捏造产品原料、工艺、功效
- ❌ 使用 `07_品牌禁用词.md` 中的词汇
- ❌ 覆盖 `outputs/` 已有文件（除非明确要求）
- ❌ 修改 `knowledge/` 中的已填内容（除非用户要求更新知识库）
- ❌ 将宗教文化内容娱乐化、猎奇化

---

## 8. 知识库维护

当用户提供了新的品牌/产品/文化信息：

1. 更新对应 `knowledge/` 文件
2. 不在 Prompt 里硬编码事实
3. 事实只存 knowledge，Prompt 只存写法规则

---

## 9. 快速命令参考

```
# 生成小红书笔记
读 inputs/{brief}.md → workflow 01 → prompts/xhs_master.md → outputs/xhs/

# 优化标题
读 outputs/xhs/{file}.md → prompts/title_optimizer.md

# 回复评论
读用户评论 → prompts/comment_reply.md

# SEO 选题
读 knowledge/seo/长尾关键词.md → workflow 05
```

---

## 10. 版本

- **Brand OS 版本**：v1.0
- **最后更新**：2026-06-28
- **维护者**：BemaGrass 品牌团队
