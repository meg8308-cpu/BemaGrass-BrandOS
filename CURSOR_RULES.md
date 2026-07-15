# Cursor Rules — BemaGrass Brand OS

> 供 Cursor Agent 在本仓库中自动遵循的规则。  
> **已同步至** `.cursor/rules/bemagrass-brand-os.mdc`（`alwaysApply: true`，每次会话自动加载）。

## 系统入口

**任何任务开始前，读取 `AI_CONTEXT.md`。**

本文件是 Cursor 侧的补充规则，不替代 `AI_CONTEXT.md`。

---

## 项目性质

这是 **BemaGrass 品牌内容操作系统**，不是普通代码项目。主要操作 Markdown 知识库与 Prompt，而非写应用代码。

---

## Agent 行为规则

### 读

1. 读 `inputs/` 或用户指令，明确平台与主题
2. 读 `knowledge/brand/05_品牌语言规范.md` 和 `07_品牌禁用词.md`（强制）
3. 按 workflow 读取相关 `knowledge/` 子目录
4. 读对应 `workflows/` 和 `prompts/`

### 写

1. 输出写入 `outputs/{platform}/`，不覆盖 unless 用户明确要求
2. 更新知识库时只改用户指定的 `knowledge/` 文件
3. 不创建用户未要求的 markdown 文档
4. 运行日志可写入 `logs/`

### 不改

- 不修改 `prompts/xhs_master.md` 等内容，除非用户要求
- 不删除 `knowledge/` 已有填写内容
- 不提交 git（除非用户明确要求 commit）

---

## 内容风格（强制）

- 东方美学、克制、温润、有根
- 无营销腔、无 AI 套话（总之、综上所述、值得一提的是…）
- 文化表述准确，不猎奇、不娱乐化宗教内容
- 遵守 `knowledge/brand/07_品牌禁用词.md`

---

## Workflow 路由

| 用户意图 | 执行 |
|----------|------|
| 小红书 / 笔记 | `workflows/01_小红书生成.md` |
| 抖音 / 短视频 / 脚本 | `workflows/02_抖音脚本.md` |
| 公众号 / 长文 | `workflows/03_公众号文章.md` |
| 图片 / 封面 / 生图 | `workflows/04_AI图片.md` |
| 批量 / 选题矩阵 | `workflows/05_批量生成.md` |
| 标题优化 | `prompts/title_optimizer.md` |
| 评论回复 | `prompts/comment_reply.md` |
| 改写润色 | `prompts/rewrite.md` |

---

## 代码与自动化

- 若需脚本，放在项目根或 `database/`，保持最小 scope
- 优先 Markdown 工作流，非必要不写代码
- 结构化数据用 `database/`，不塞进 Prompt

---

## 文件约定

```
inputs/     → 人工 brief，AI 只读
outputs/    → AI 生成结果
knowledge/  → 品牌事实，AI 读为主、写需授权
prompts/    → Prompt 模板，改需授权
workflows/  → 流程定义，改需授权
logs/       → 运行记录
```

---

## 错误处理

- 知识库缺失 → 告知用户，不捏造，可生成带「待确认」标记的草稿
- brief 不清晰 → 先问 1–2 个关键问题，不猜测产品/平台
- 冲突信息 → 以 `knowledge/brand/` 为准
