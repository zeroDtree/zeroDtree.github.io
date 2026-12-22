# 项目规则

## 不要为 Markdown 内容改动自动构建站点

- 修改 `content/**/*.md` 或 `bibliography.bib` 后，默认不要运行 Quartz 构建：`npx quartz build`、`npm run quartz -- build`、`npm run docs`，也不要触发 `prebuild` / `install-plugins`。
- Markdown 改动的默认验证是文本级的：检查 wiki 链接与引用、按需运行 `python3 dag.py`、用 `git diff` 复核。`public/` 是构建产物且已被 `.gitignore` 忽略。
- 仅在以下情况构建：用户明确要求构建或预览；改动涉及 `quartz.config.yaml`、`quartz.ts`、`quartz/**`、`my-plugins/**`、主题/样式/布局/资源，且必须验证渲染结果。
