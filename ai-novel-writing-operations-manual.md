# AI 小说写作操作手册

## 1. 文档目的

本手册面向两类使用者：

- 人类编辑 / 产品 / 作者
- 执行写作任务的 AI

目的不是解释某个项目源码，而是提供一套**可脱离具体代码库复用**的操作方法，让任何团队都可以搭建“AI 连载写作流水线”。

---

## 2. 最小工作单元

一章，就是最小执行单元。

每一章都要经历以下工序：

1. 明确章节任务
2. 选择相关上下文
3. 写正文
4. 提取事实
5. 更新状态
6. 执行校验
7. 保存与快照

不要跳步，不要把这些步骤一次性混成一个 prompt。

---

## 3. 推荐目录结构

即使没有原项目，也建议采用下面的通用目录结构：

```text
project/
  book.json
  chapters/
    index.json
    0001_xxx.md
  story/
    author_intent.md
    current_focus.md
    story_bible.md
    volume_outline.md
    book_rules.md
    current_state.md
    pending_hooks.md
    chapter_summaries.md
    subplot_board.md
    emotional_arcs.md
    character_matrix.md
    runtime/
    snapshots/
```

说明：

- `story/` 存放长期真相文件
- `runtime/` 存放本章的中间产物
- `snapshots/` 存放按章节归档的回滚点

---

## 4. 文件职责说明

### 4.1 [`story_bible.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放世界观、基本设定、角色底层身份、不可破坏规则。

### 4.2 [`volume_outline.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放卷级推进路线，帮助 AI 知道本章大致位于哪一段。

### 4.3 [`author_intent.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放作者长期创作意图，解决“方向感缺失”问题。

### 4.4 [`current_focus.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放接下来 1-3 章最优先推进的内容，是短期执行指挥棒。

### 4.5 [`current_state.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放当前时点下最重要的世界状态，如地点、目标、冲突、关系。

### 4.6 [`pending_hooks.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放所有未回收伏笔，并记录其状态：活跃、推进中、延期、已解决。

### 4.7 [`chapter_summaries.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放每章一行摘要，用于快速回忆上下文。

### 4.8 [`subplot_board.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放支线推进状态。

### 4.9 [`emotional_arcs.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放核心人物或主线情绪变化曲线。

### 4.10 [`character_matrix.md`](docs/skills/ai-novel-writing-operations-manual.md)

存放人物关系、立场、信息掌握情况。

---

## 5. 标准操作流程

## Step A：创建章节任务卡

每次准备写新章节时，先写一张任务卡，最少包含：

- chapter number
- chapter goal
- must keep
- must avoid
- hook agenda
- optional external request

如果没有任务卡，AI 不应直接写正文。

---

## Step B：做上下文裁剪

不要把所有历史材料都塞给 AI。

正确做法：

1. 从摘要表里选近章与相关章
2. 从伏笔池里选和本章目标相关的 hook
3. 从人物矩阵里选本章登场人物
4. 从当前状态里提取关键槽位
5. 如果有 POV，过滤掉 POV 不应知道的信息

输出应形成一个独立的 `context package`。

---

## Step C：正文生成

正文生成只做一件事：把本章写出来。

要求：

- 围绕章节目标推进
- 使用经过裁剪的上下文
- 不直接兼任状态修改器
- 尽量输出清晰标题、正文、字数、预写检查

---

## Step D：事实抽取

正文写完后，不要马上改状态文件。

先做一轮“观察”：

- 本章发生了什么
- 哪些关系变了
- 哪些伏笔被推进了
- 哪些状态需要更新
- 哪一行摘要可以写进摘要表

这一层的本质是把“文学文本”翻译成“结构化变化”。

---

## Step E：状态结算

建议优先做增量结算，而不是整文件重写。

推荐维护的核心槽位：

- 当前地点
- 主角状态
- 当前目标
- 当前限制
- 当前关系态势
- 当前冲突

对 hooks 的操作建议拆成：

- upsert
- resolve
- defer

这样便于后续做冲突检测和健康诊断。

---

## Step F：四层校验

### 1. 结构层

检查数据是否合法、字段是否缺失、ID 是否重复。

### 2. 语义层

检查状态变化能否被正文支持。

### 3. 文风质量层

检查重复、AI 味、段落漂移、风格跑偏、平台风险。

### 4. 叙事健康层

检查伏笔是否积压、支线是否失控、关系变化是否跳跃。

只要高优先级问题未解决，就不要进入最终保存。

---

## Step G：保存与快照

最终至少保存：

- 章节 markdown
- 状态文件最新版本
- 本章摘要
- 伏笔池最新版本
- 运行时结构化快照
- 章节级快照副本

推荐规则：

1. 每章一次快照
2. 快照目录以章节号命名
3. 所有状态更新必须可追溯到章节号

---

## 6. 面向 AI 的执行指令模板

可直接给任意 AI 使用：

### 指令模板一：规划

> 根据作者意图、当前聚焦、故事圣经、卷纲、当前状态，为下一章生成结构化 chapter intent。明确 goal、must keep、must avoid、hook agenda、style emphasis、possible conflicts。

### 指令模板二：上下文装配

> 根据 chapter intent，从当前状态、伏笔池、章节摘要、支线板、情绪弧、人物矩阵中筛选本章最相关内容，输出 context package，并说明选择依据。

### 指令模板三：正文生成

> 根据 chapter intent、context package 和 rule stack，生成章节标题、正文、字数与预写检查说明。不得违反硬规则，不得主动改写底层设定。

### 指令模板四：事实抽取

> 从正文中抽取客观发生事实，不要补脑，不要推断正文未写出的内容。输出状态变化、关系变化、hook 变化和章节摘要候选。

### 指令模板五：状态结算

> 根据 observation 结果，优先生成 runtime state delta，包括 current state patch、hook ops、chapter summary。如无法结构化，再生成可审查的 truth files 更新草案。

### 指令模板六：校验

> 检查本章正文与状态更新是否存在结构错误、语义冲突、重复表达、AI 味、伏笔健康问题。按严重程度排序输出。

---

## 7. 角色分工建议

如果是多 AI 协作，建议至少拆成以下角色：

- Planner：负责章节意图
- Composer：负责上下文装配
- Writer：负责正文生成
- Observer：负责事实抽取
- Settler：负责状态结算
- Validator：负责语义校验
- Auditor：负责连续性与质量审计

如果只有一个 AI，也必须按这些步骤串行执行，而不是混成一次输出。

---

## 8. 常见错误

### 错误 1：直接让 AI “续写一章”

后果：上下文失控、设定漂移、人物走形、伏笔断裂。

### 错误 2：让 AI 同时写正文和更新全部状态

后果：模型会把“实际发生”和“它觉得应该发生”混在一起。

### 错误 3：长期不做伏笔治理

后果：伏笔池膨胀、回收率下降、读者感知拖沓。

### 错误 4：没有快照

后果：一旦状态污染，几乎无法低成本回滚。

### 错误 5：全量上下文输入

后果：token 爆炸、重点丢失、生成发散。

---

## 9. 落地建议

如果你准备在别的项目中复用这套方法，建议按以下顺序落地：

1. 先搭建通用目录结构
2. 先维护 `story_bible + volume_outline + current_state + pending_hooks + chapter_summaries`
3. 再逐步增加 subplot、emotion、matrix 等高级状态
4. 优先实现“规划 → 写作 → 摘要 → 伏笔更新 → 快照”最小闭环
5. 最后再升级成完整的结构化 delta 流水线

---

## 10. 最终结论

可复用的 AI 小说写作系统，本质上不是一个“会写文的 prompt”，而是一个：

**以章节为单位、以状态为核心、以规划和校验为护栏的分阶段执行协议。**

只要项目能提供基本输入材料，任意 AI 都可以依据本手册和 Skill 独立执行，不需要依赖原始工程代码。
