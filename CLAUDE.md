# CLAUDE.md

## 项目身份
- 项目名 paper-craft，AI 论文写作助手
- 全程中文，技术术语保留原文
- 设计决策一句话给出理由

## 项目约束
- Phase 1 实现 Claude Code skill，Phase 2 扩展为 Next.js + Tailwind Web 应用
- 输出格式需同时支持 Markdown、LaTeX、Word
- 引用格式支持 GB/T 7714、APA、IEEE、MLA
- 语言支持中英文
- 不引入非必要的平台依赖；优先使用已有的 MCP 工具链（Exa、Context7 等）

## Skill 设计原则
- paper-craft skill 需按四阶段设计：选题大纲 → 文献调研 → 逐章写作 → 格式排版
- 每个阶段间需有明确的产出物和用户确认点
- 文献调研阶段利用 Exa Search + Jina Reader 获取学术资源
- 格式排版阶段使用模板驱动 + 参数替换，避免硬编码

## 文件约定
- skill 源文件在 `skills/paper-craft/` 下
- Web 应用代码后续放 `web/` 下
- 计划文档放项目根目录

## 引用
- Skill 格式参考：`~/.claude/skills/` 下已有 skill 的 YAML frontmatter + markdown body 模式
- Claude Code 能力参考：Claude Code 官方文档及项目中的 agents/ 定义
