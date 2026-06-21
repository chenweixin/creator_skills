# Creator Skills

> 从真实生产问题中沉淀的开源 [Claude Code](https://claude.com/claude-code) / Codex Skill 集合。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-1-blue.svg)](#-skill-列表)

每一个 skill 都不是凭空设计的，而是先解决作者自己遇到的具体问题、反复打磨到稳定后，再抽象成与具体内容解耦的通用版本开源出来。

## 📦 Skill 列表

| Skill | 说明 | 适用工具 |
|-------|------|---------|
| [article-illustration](skills/article-illustration/) | 用 image-gen 为技术文章 / 飞书文档生成简洁、专业、风格统一的配图。覆盖配图位置判断、参考图风格迁移、五种命名风格（各带锁定配色）、渲染错误防治。 | Claude Code · Codex |

## 🚀 快速开始

### 安装

把目标 skill 目录复制到工具的 skills 路径下：

```bash
# Claude Code（用户级，全项目可用）
cp -r skills/article-illustration ~/.claude/skills/

# Codex
cp -r skills/article-illustration ~/.codex/skills/
```

或克隆整个仓库后软链接：

```bash
git clone https://github.com/chenweixin/creator_skills.git
ln -s "$(pwd)/creator_skills/skills/article-illustration" ~/.claude/skills/article-illustration
```

> **生图能力前置要求（`article-illustration`）**：该 skill 必须用图像生成模型出图。
> - **Codex**：直接用内置 `image-gen`，无需额外配置。
> - **Claude Code**：本身不含生图能力，需先连接一个生图类 MCP（如包装 Flux / DALL·E / Gemini-image / SDXL 的 MCP server）；未配置时 skill 会提示并停止，不会退化成代码绘图。
> - 也可在对话里显式指定要用的生图工具，skill 会优先用你指定的。

### 使用

skill 安装后由 Agent 按 `description` 自动触发，也可显式调用。以 `article-illustration` 为例：

```text
帮我给这篇飞书文档配图：<飞书文档链接>
```

```text
给这篇文章配图，参考这张图的风格：<贴入文章 + 参考图>
```

Agent 会自动完成：读取内容 → 推荐风格 → 规划每节配图 → 逐张生成 → （飞书场景）确认后写回。你只需提供内容，并在关键节点确认。

## 📂 仓库结构

```
creator_skills/
├── README.md                       # 本文件
├── LICENSE                         # MIT
└── skills/
    └── article-illustration/
        └── SKILL.md                # skill 定义（frontmatter + 正文）
```

每个 skill 自包含于 `skills/<skill-name>/` 目录，核心是 `SKILL.md`：
- **frontmatter** 的 `name` / `description` 决定 skill 何时被触发；
- **正文** 是触发后加载的工作流与约束。

详见 [skill-creator 规范](https://docs.claude.com/en/docs/claude-code/skills)。

## 🤝 贡献

欢迎提交新 skill 或改进现有 skill：

1. Fork 本仓库；
2. 在 `skills/<your-skill-name>/` 下新建 `SKILL.md`，参照现有 skill 的结构；
3. 确保 `description` 清楚写明「做什么」和「何时触发」；
4. 提交 Pull Request，并在描述里附上真实使用场景与效果。

设计原则：
- **源于真实问题** —— 先解决具体问题，再抽象成通用版本；
- **与内容解耦** —— skill 只管方法和约束，不内置特定文章 / 项目的细节；
- **对用户简单** —— 用户只提供内容，判断和执行交给 skill。

## 📄 License

[MIT](LICENSE) © chenweixin
