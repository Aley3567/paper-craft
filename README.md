# paper-craft

AI 驱动的论文写作助手 —— 从选题到排版，让写论文不那么痛苦。

## 定位

paper-craft 是一个全流程论文写作辅助工具，覆盖学术期刊论文、课程/毕业论文、通用学术写作三种场景。它先以 Claude Code skill 形态提供命令行交互体验，后续扩展为 Next.js Web 应用。

## 核心功能

| 阶段 | 功能 | 说明 |
|------|------|------|
| 1. 选题与大纲 | 选题建议、论文结构大纲生成 | 根据研究方向生成结构化提纲 |
| 2. 文献调研 | 文献搜索、综述生成、引用管理 | 联网搜索 + 文献整理 + 自动引用 |
| 3. 逐章节写作 | 分章节引导写作、内容润色 | 按学术规范逐章推进 |
| 4. 格式排版 | 引用格式、多格式输出 | APA/IEEE/MLA/GB/T 7714，输出 Markdown/LaTeX/Word |

## 支持范围

- **论文类型**：学术研究论文、课程/毕业论文、通用写作
- **语言**：中文 + 英文
- **引用格式**：GB/T 7714（中文）、APA/IEEE/MLA（英文）
- **输出格式**：Markdown、LaTeX、Word

## 技术栈

- **Phase 1**（当前）：Claude Code Skill（`/paper` 触发）
- **Phase 2**（规划中）：Next.js + Tailwind Web 应用

## 项目结构

```
paper-craft/
├── README.md              # 项目概述
├── CLAUDE.md              # 项目级 Claude 指令
├── skills/
│   └── paper-craft/
│       └── SKILL.md       # paper-craft skill 定义
└── web/                   # Web 应用（后续）
```

## 使用方式

在 Claude Code 终端中输入 `/paper` 触发 skill，按照引导选择论文类型和当前阶段即可开始。
