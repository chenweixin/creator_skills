---
name: article-illustration
description: 用图像生成模型为技术文章或文档添加简洁、专业的配图和示意图。适用场景：(1) 用户想为文章或飞书文档添加配图；(2) 用户提供参考图，希望迁移其风格用于新配图；(3) 之前的生图配图效果差（审美不佳、文字乱码、元素混乱、图标风格不一致）。用户只需提供文章内容，skill 自动完成规划、生图、校验。所有图片必须用图像生成模型生成（Codex 用内置 image-gen，Claude Code 用生图类 MCP），严禁用 Python/PIL/matplotlib 等代码绘图代替。
---

# 文章配图

## 调用后的执行流程

**硬约束（优先级最高，任何情况下不得违反）：**
所有图片必须通过**图像生成模型**生成。禁止使用 Python 脚本、PIL、matplotlib、svgwrite 或任何编程方式渲染图片——无论是为了"稳定性"还是"可控性"。生成结果不理想时，重新调整 prompt 再试，不得转为代码绘图兜底。

**选用哪个生图工具（开始前先确定）：**
- 用户明确指定了某个生图工具 → 用用户指定的。
- 否则在 **Codex** 环境 → 默认用内置 **`image-gen`**。
- 否则在 **Claude Code** 环境 → 用当前已连接的生图类 MCP 工具（用 `ToolSearch` 搜 image / generate 关键词确认）。若没有任何生图工具可用 → 告知用户需要先配置一个生图 MCP，并停止，不要退化成代码绘图。

先判断输入类型，再走对应分支。

### 输入：飞书文档链接

按顺序执行，不得跳步：

**1. 环境检查**

在做任何事之前先运行这两条：
```bash
which lark-cli
lark-cli docs +fetch --api-version v2 --doc "<url>" --scope meta
```
- `lark-cli` 不存在 → 告知用户安装，停止。
- 返回权限错误 → 告知用户检查文档分享设置（需要「链接分享」或已被添加为协作者），停止。

**2. 读取内容**

调用 `lark-doc` skill 拉取完整文档。提取：标题、各级章节标题、正文内容，以及**每个章节是否已有图片**（记录有图的章节列表）。

**3. 配图设计** — 同下方「输入：文章文本」流程的第 2–6 步。

**4. 确认回写**

所有图片生成完毕后，询问用户："要把这些图片写入飞书文档吗？"
- 是 → 调用 `lark-doc` skill，使用 `docs +update --command block_insert_after` 将每张图插入对应章节标题之后。XML 格式参考 `lark-doc` skill。
- 否 → 仅提供图片下载。

### 输入：文章文本（粘贴）

1. 读取文章内容。
2. **确定风格**（二选一，不要跳过）：
   - 用户提供了参考图 → 用「参考图风格迁移」章节提取风格信号，映射到最接近的命名风格；
   - 没有参考图 → 根据文章的受众、用途、内容类型，从「风格选择」章节的五种风格中**推荐一种**，一句话说明原因，等用户确认或更换。判断依据：演讲 / 分享材料优先风格 A；系统架构类优先风格 B；产品介绍类优先风格 C；强冲击力封面优先风格 D；面向开发者的技术文档优先风格 E。
3. 风格确认后，锁定「视觉系统」中的视觉层级、颜色语义、单一逻辑约束，全套图共用。形状语言由所选风格决定，不另行规定。
4. 给出配图方案：每个章节一行，注明图表类型和原因。等用户确认后开始生图。
5. 逐张生成，每张展示后再生成下一张。
6. 渲染错误静默修复，第二次仍失败才告知用户。

## 配图位置判断

逐节扫描，默认**不加配图**，满足以下任一条件才加。

**已有配图的章节，单独处理：**

读取内容后，先统计哪些章节已有图片，再做以下判断：

- 该章节的图是否和正文内容匹配？（图示意的是这一节的核心概念，还是和内容无关）
- 图的风格是否和准备新生成的图一致？

在配图方案里，对有图的章节标注状态，不要默认跳过或默认替换：
- `✓ 保留` — 图和内容匹配、风格一致
- `? 待确认` — 图存在但内容匹配度低，或风格明显不同，附上原因让用户决定
- `+ 补充` — 章节有图，但图只覆盖了部分内容，还有另一个子概念值得加一张

用户确认方案时，对标注 `? 待确认` 的章节明确询问：保留原图、替换、还是跳过。

**应该加配图的情况：**
- 章节引入了涉及结构、关系或流程的核心概念——纯文字会让读者凭空构建心智模型
- 章节在对比两个或多个事物（选项、阶段、角色、取舍）
- 章节在描述一个流程或步骤序列
- 章节是全文最长或信息密度最高的段落——视觉留白可以缓解阅读疲劳
- 章节是全文的概念核心（通常是第一个或第二个主要章节）

**不应该加配图的情况：**
- 章节只陈述一个用一句话就能说清的事实或定义
- 章节是过渡段（如"下一节我们将……"）
- 章节是简短的旁注、提示框或注脚
- 章节已经有表格或列表承担了同样的作用

**位置规则：**
- 每个主要章节最多一张图——即使该章节同时满足多个条件，也只加一张
- 图片放在章节开头 1–2 句话**之后**（不要顶在最前，也不要埋在最后）
- 全文配图总量：以每 400–600 字一张为目标

提方案时，写明每张图放在哪个章节以及原因（一个短语即可），方便用户针对具体项目调整。

## 视觉系统

**在生成第一张图之前定义，整套图共用，不在单张图里临时决定。**

### 形状语言（由所选风格决定，全套统一）

形状语言不独立规定，而是跟随「风格选择」里选定的那一种风格——风格 A 用线稿图标、风格 B 用等轴测块、风格 C 用圆润几何图标、风格 D 用扁平形状、风格 E 用蓝图线条。**一旦选定，整套图沿用同一套形状语言，不在单张图里临时换。**

唯一的通用约束：容器（包裹一组元素的区域）和元素本身必须视觉上可区分——容器用更淡的填充或虚线边界，元素用主色或实线。

### 视觉层级规则

每张图必须有且只有一个主角元素：
- **主角**：最大、或颜色最深/最饱和、或描边最粗
- **配角**：比主角小 30–50%，颜色降饱和度
- **背景信息**：最小，用灰色或最浅的色盘色

禁止：所有节点大小相同、颜色权重相同——这会导致读者不知道先看哪里。

### 颜色语义角色（跨图统一）

确定风格后，为颜色分配语义角色，**整套图共用同一套映射**，不允许同一颜色在不同图里代表不同含义：

| 角色 | 用途 | 示例（风格 A） |
|---|---|---|
| 主角色 | 核心概念、最重要的节点 | 橄榄绿 |
| 配角色 | 次级元素、支撑概念 | 深墨色描边 |
| 背景色 | 容器、区域划分 | 暖米色 `#F5F0E8` |
| 强调色 | 唯一高亮点，每图最多出现一次 | 留白反衬 |

在配图方案里写明每种颜色对应的语义角色，生图时在 prompt 里明确指定："[核心元素] in [主角色], [次级元素] in [配角色]"。

### 每张图只用一种视觉逻辑

- 流程图（有方向、有步骤）
- 关系图（中心节点 + 外围）
- 对比图（并列、两区域、光谱）
- 层级图（上下堆叠、嵌套）
- 时间轴（线性左→右）

**不要在一张图里混用两种逻辑**（如左边放循环图、右边放列表）。如果内容涉及两个逻辑，要么选一个更重要的，要么拆成两张图。

### 信息密度上限

单张图的概念数量超过 5 个时，优先删减到核心，而不是压缩布局把所有内容塞进去。被删的概念用文字写进正文，不必全部放进图里。

## 配图质量标准

- **遮住正文能读懂**（最重要）——遮住文章，单看这张图应能说出这一节在讲什么。做不到就是太抽象，重画。这条优先于"少字"和"美观"。
- **关键元素带短标签**——不要把所有文字推给图注。1–4 字的标签直接画在元素旁，让图自解释；整段说明才留给正文。
- **拒绝万能隐喻**——图标紧贴本节具体内容。指南针 / 对勾 / 星芒 / 发光球这类套到任何文章都成立的符号 = 没表达，不许用作主视觉。
- **简洁上限**（所有风格通用）——每个元素都是简洁图标，复杂度一致。不要把单个概念过度渲染：CLI 就是一个终端窗口，不是终端里塞引擎；模型就是一个简洁图标，不是繁复的机械结构。无内部机械细节、无铜版画排线、无密集工程示意。
- **每张图最多 3–5 个视觉元素**，留足白空间
- **2–3 个强调色**搭配中性底色

三种最常见的失败：
1. 描述主题（"画一张关于 X 的图"）而不是描述视觉（"三个带标签的阶段，左到右，箭头连接"）。始终描述构图和元素。
2. 为了"好看"做成无字纯隐喻装饰画——美但读不懂。审美和具体不是二选一，科普插图两者都要。
3. 把单个图标过度渲染成繁复插画——一个概念一个简洁图标，内部不加细节。

## 风格选择

**在开始生图前选定一种风格，全套图不得混用。** 使用有名字的风格而不是纯描述性语言——生图模型对命名风格的识别远比描述词稳定。

### 生图模型的默认失败模式

**必须主动阻断**：当 prompt 包含结构化内容（流程、层级、分类），生图模型会自动退化为"彩色圆角矩形 + 标签 + 箭头"模式——无论你写了什么风格锚词。这是所有版本审美感不足的根本原因。

阻断方法：
1. prompt 里明确写 `This is an illustration, NOT a flowchart. Do not put concept words inside plain labeled boxes.`
2. 用 Layout 描述元素和它们的布局关系（如"three icons left to right, connected by arrows"），而不是只列概念名称让模型自己排版——但也不要写成带人物、背景、故事感的叙事场景（参见风格 A 的 Layout 写法）。
3. 每条 prompt 末尾加：`If concepts are represented as plain labeled boxes connected by arrows, the image has failed.`

以下五种风格经过验证适合技术文章配图，按设计感从高到低排列：

---

### 风格 A：极简线性图标风（设计感最强，推荐优先尝试）

干净的现代线性图标，暖米色底，橄榄绿 + 深墨色。视觉语言像现代图标库（Lucide / Feather）：每个图标是**几笔画成的简洁轮廓**，旁边带短标签，看图就能读懂——不是繁复的铜版画，也不是无字的装饰画。整体平面，无透视、无机械细节。

**适合**：演讲分享材料、需要设计感和美观度的文章配图。

**风格锚词**（固定用这一个，不要替换）：
- `clean minimalist line-art icons, modern flat infographic, labeled`

**Prompt 模板**：
```
Clean minimalist line-art icons, modern flat infographic, labeled.
Warm cream background (#F5F0E8). Uniform thin ink strokes. Olive green (#6F7F45) and dark ink accents.
Layout: [用图解结构描述布局：如"three labeled icons left to right connected by thin arrows" / "central icon with four labeled icons around it"].
Icons: [concept 1 as a simple icon, e.g. "a terminal window"], [concept 2 as simple icon], [concept 3] — max 5.
Each icon is a SIMPLE flat outline drawn in a few strokes, like a modern icon set. Each has a concise label (1-4 Chinese chars or 1 English word) beside it.
Pick a concrete icon matching THIS section's content, not generic decoration (no filler compass/checkmark/sparkles).
CRITICAL: keep every icon equally simple and minimal. No internal mechanical detail, no engraving, no cross-hatching, no 3D, no ornate complexity. A terminal is just a window with a prompt cursor — nothing inside it.
No human figures. No landscape backgrounds. No photorealism. No bold filled shapes.
```

**关键原则**：
- **简洁上限**：每个图标都是几笔能画完的轮廓，所有图标复杂度一致。反例（本风格最易翻车处）：把 CLI 画成终端里塞引擎、把脚手架画成带螺栓的管道——一个概念 = 一个最简图标，内部不加细节。
- **带短标签**：每个图标旁标 1–4 字，让图脱离正文也能读懂，不要把文字全推给图注。
- **拒绝万能隐喻**：图标紧贴本节内容。反例：指南针/对勾/星芒，套到任何文章都成立。正例：讲"RAG 检索外部知识"画一个数据库连到模型，而不是抽象发光球。
- **验收**：① 遮住正文能否看懂这节在讲什么？② 每个图标是否都简单到能在 16×16 像素下认出？两条都满足才算合格。

---

### 风格 B：等轴测系统图（结构清晰，适合架构类）

2.5D 等轴测视角，软阴影，平台和模块以立体形式呈现。信号：这是一个有结构、有规模感的系统。

**适合**：系统架构图、模块关系图、多组件说明。

**配色**：
- 背景：`#F0F4F8`（冷调浅灰蓝）
- 主体平台 / 核心元素：`#7EBDC2`（消色调青绿）
- 次要模块：`#F0B38E`（暖桃色）、`#A8C5A0`（灰绿）
- 轮廓线：`#2D3A4A`（深蓝灰）
- 阴影：10% 透明度的轮廓色

**风格锚词**（固定用这一个）：
- `clean isometric icons, simple flat blocks, muted pastel tech infographic`

**Prompt 模板**：
```
Clean isometric icons, simple flat blocks, muted pastel tech infographic.
Background #F0F4F8, dark slate outlines #2D3A4A, soft drop shadows.
Layout: [描述模块的等轴测空间排列，如"three labeled blocks in a row" / "a central block with connected satellite blocks"].
Blocks: [block 1 with label "标签"], [block 2 with label], [block 3] — max 5.
Each block is a SIMPLE isometric shape with a short label beside it — not a detailed miniature building or machine.
Primary elements in #7EBDC2, secondary in #F0B38E or #A8C5A0.
Consistent isometric angle. No interior detail. No photorealism. No narrative scene.
```

---

### 风格 C：Notion / Linear 极简插画（干净，适合产品说明）

细线条，暖白背景，圆润几何图标，极浅阴影或无阴影。亲和、现代、不抢眼。

**适合**：产品介绍、功能说明、轻量级说明图。

**配色**：
- 背景：`#FAF9F6`（暖白，Notion 标志性底色）
- 图标描边 / 文字：`#37352F`（Notion 标志性暖黑）
- 主要强调色：`#E9A84C`（暖琥珀，用于关键图标或节点）
- 次要强调色：`#6B8FA8`（消色调石板蓝，用于辅助元素）
- 浅填充：`#EEE9E0`（暖浅棕，用于容器或卡片背景）

**风格锚词**（固定用这一个）：
- `Notion-style line icons, warm minimal flat infographic, labeled`

**Prompt 模板**：
```
Notion-style line icons, warm minimal flat infographic, labeled.
Background #FAF9F6, warm white, generous whitespace.
Layout: [布局描述，一句话，如"three labeled icons left to right"].
Icons: [icon 1 with label "标签"], [icon 2 with label], [icon 3] as rounded geometric shapes — max 5.
Strokes in #37352F, accent #E9A84C for key icon, secondary #6B8FA8.
Each icon is a simple rounded outline with a short label. Thin consistent strokes.
No gradients. No drop shadows. No 3D blob characters or cartoon people. No clutter.
```

---

### 风格 D：Kurzgesagt 教育插画（视觉冲击强，适合概念解释）

深色底，高饱和度强调色，扁平几何 + 角色元素，适合讲复杂概念时抓住注意力。

**适合**：核心概念解释、封面图、需要强视觉冲击的重点章节。

**配色**：
- 背景：`#1B2D45`（深海蓝，Kurzgesagt 标志性深底色）
- 主要强调色：`#4ECDC4`（青绿，用于核心元素）
- 次要强调色：`#FF6B6B`（珊瑚红，用于对比或冲突元素）
- 高光：`#FFD93D`（亮黄，用于最重要的节点或文字）
- 中间调：`#2C4B6E`（中蓝，用于次级平台或背景层）

**风格锚词**：
- `in the style of Kurzgesagt, flat vector illustration, vibrant colors`
- `educational explainer illustration, bold flat design, Kurzgesagt aesthetic`

**Prompt 模板**：
```
[风格锚词], deep navy background #1B2D45.
Scene: [场景描述，可含角色或拟人化元素，但围绕本节一个核心概念，不堆砌].
Key elements carry short labels (1-4 chars) so the concept is readable.
Primary elements in #4ECDC4, contrast elements in #FF6B6B, highlights in #FFD93D.
Bold flat shapes, clean vector, no texture, no gradients. Playful but informative.
```

> 风格 D 是唯一允许角色/场景的风格（用于封面、强冲击章节）；其余四种风格禁止叙事场景。即便用 D，也要围绕单一核心概念，不要画成信息过载的繁忙画面。

---

### 风格 E：蓝图 / 暗色工程图（高级感强，适合技术向读者）

白线条在深蓝或深色背景上，工程蓝图美学，精密感。

**适合**：面向开发者或技术读者的文章，强调精确和严谨。

**配色**：
- 背景：`#0D1B2A`（深海军蓝，蓝图底色）
- 主线条 / 文字：`#E8EDF2`（冷白）
- 网格线：`#1C3047`（比背景略亮的蓝，低对比度）
- 主要强调色：`#4FB0E0`（电光蓝，用于关键节点或高亮路径）
- 次要强调色：`#E0A23C`（琥珀，唯一暖色，每图最多用一次）

**风格锚词**（固定用这一个）：
- `minimal blueprint-style line icons, white lines on dark navy, labeled`

**Prompt 模板**：
```
Minimal blueprint-style line icons, white lines on dark navy, labeled.
Background #0D1B2A.
Layout: [描述结构和连接关系，不要叙事场景，如"three labeled nodes connected by lines"].
Icons: [icon 1 with label "标签"], [icon 2 with label], [icon 3] — max 5.
Each icon is a SIMPLE outline with a short label — not an intricate schematic, no dimension lines, no mechanical interior detail, no dense engineering drawing.
Lines and text in #E8EDF2, subtle grid in #1C3047.
Key elements highlighted in #4FB0E0, at most one amber #E0A23C accent per image.
No photorealism. No gradients.
```

## 内容类型与图表类型对照

| 内容类型 | 图表类型 |
|---|---|
| 演进 / 历史 | 水平时间轴，带阶段节点 |
| 对比 / 取舍 | 韦恩图 / 四象限 / 色谱条 |
| 流程 / 步骤 | 极简流程图，4–6 步 |
| 抽象概念 | 隐喻插图（冰山、光谱、桥梁……） |
| 分工 / 划分 | 双区域构图，带边界线 |
| 层级 / 分层 | 堆叠图或分层蛋糕图 |

## 参考图风格迁移

只提取**风格信号**，不复制排版：

| 提取（复制这些） | 忽略（排版专属） |
|---|---|
| 色盘——列出 3–5 个颜色名称 | 列数或分区数量 |
| 线宽——细 / 中 / 粗；锐利 / 圆润 | 元素的排列位置 |
| 阴影——无 / 平涂 / 淡阴影 | 文字排版位置 |
| 密度——稀疏 / 适中 / 密集 | 整体轮廓形状 |
| 图标风格——几何 / 有机 / 仅描边 / 实心填充 | |

将提取结果压缩为一句话，加在每条 prompt 的最前面：
> "In the style of [mood]: [line weight], [palette], [shading], [icon style]."

## 常见渲染错误

| 现象 | 修复方式 |
|---|---|
| 文字乱码 / 完全不可读 | 重新生成一次；若仍乱码，将该标签移到文章图注，图内用编号或符号代替 |
| 元素过多，看不清重点 | prompt 中视觉名词控制在 3–4 个以内 |
| 图片像素材库通用配图 | 加一个具体的风格锚词 |
| 图标形状不统一 | 锁定一种："all icons outline-only, 2px stroke, rounded corners" |
| 比例不对 | 明确描述："left third … right two-thirds …" |

## 领域专属视觉词汇

对于细分领域（AI、金融科技、生物等），用户可以在文章旁边提供一份 `visual-vocab.md`，写明该领域偏好的视觉隐喻和需要回避的陈词滥调。有则加载，无则跳过。
