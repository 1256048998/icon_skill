# Icon Library Selection Skill

一个通用的 AI 编码技能，强制模型在生成 UI 图标时使用高质量图标库，告别手写丑陋 SVG。

支持四大图标库：
- **[Lucide](https://lucide.dev/)** — 现代轻量，多框架原生支持
- **[Remix Icon](https://remixicon.com/)** — 阿里巴巴出品，2000+ 图标，中文友好
- **[IconPark](https://iconpark.oceanengine.com/)** — 字节跳动出品，支持多色主题
- **[Heroicons](https://heroicons.com/)** — Tailwind 团队出品，极简精选

## 支持的 AI 编程工具

| 工具 | 安装路径 | 激活方式 |
|------|----------|----------|
| Claude Code | `.claude/skills/` | 输入 `/icon-library-selection` |
| Codex / OpenCode | `.skills/` | 自动加载 |
| Cursor | `.cursorrules` 或 `.cursor/skills/` | 自动生效 |
| 其他支持 Skills/Rules 的工具 | 参照各自文档 | — |

## 安装

1. 将 `icon-library-selection.skill.md` 下载到你的项目对应的 skills 目录。
2. 根据你的工具，可能需要手动激活（Claude Code 中输入 `/icon-library-selection`）或自动生效。
3. 开始 vibe coding，享受高质量图标！

## 功能

- 🎯 **用户主动选择** — 首次使用时让用户从 4 大图标库中选择
- 🧠 **智能自动推荐** — 根据项目技术栈自动推荐最合适的库
- 📝 **500+ 语义→图标名精准映射** — 覆盖 Lucide / Remix Icon / IconPark / Heroicons 四库对照
- 🎨 **统一主题和尺寸** — 保持视觉一致
- 🚫 **强制禁止手写 SVG** — 从源头保证图标质量

## 图标库选择指南

| 场景 | 推荐库 |
|------|--------|
| shadcn/ui、Next.js、现代 React 栈 | **Lucide** |
| Tailwind CSS 项目 | **Heroicons** 或 **Lucide** |
| 中文/国内业务 | **Remix Icon** 或 **IconPark** |
| 需要多色/主题切换 | **IconPark** |
| 追求图标数量最多 | **IconPark** 或 **Remix Icon** |
| 追求包体积最小 | **Heroicons** 或 **Lucide** |

## 贡献

欢迎提交 PR：
- 增加更多图标语义映射
- 优化库选择策略
- 补充更多 AI 工具的安装说明

## 许可证

MIT
