# visual-explainer

DSH 技能分组仓：**visual-explainer**

- **上游**：https://github.com/nicobailon/visual-explainer （MIT）
- **说明**：保留与上游 1:1 一致的目录结构，技能位于 `plugins/visual-explainer/SKILL.md`，由 `dsh-extensions/install-skill.sh` 软链进 `~/.dsh/skills/visual-explainer`。

## 本仓的本地改动（相对上游）

除本说明文件外无内容改动。渲染器 `plugins/visual-explainer/kit/render.mjs` 为零外部依赖纯 Node ESM（已内置 vendored Pele），可在软链目录直接生成独立 HTML；可选的 Playwright 自动视觉巡检在未安装 `playwright-core` 时自动跳过，不影响 HTML 输出。
