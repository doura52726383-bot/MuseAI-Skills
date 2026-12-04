# 公开项目 Skill

新增目录与原有 MuseAI 存档分开，只收录公开上游的三个 Skill，保留 Apache-2.0 许可证和适用的 NOTICE。

| Skill | 用处 | 上游（固定版本） |
| --- | --- | --- |
| playwright | 网页流程验收、截图 | [OpenAI Skills](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/playwright) |
| gh-fix-ci | GitHub Actions 失败排查 | [OpenAI Skills](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-fix-ci) |
| frontend-design | 前端视觉与版式 | [Anthropic Skills](https://github.com/anthropics/skills/tree/6e83444ffacecd38b93d1be8381967de84a427f6/skills/frontend-design) |

在打开包含 `.agents/skills/` 的仓库或项目的 Codex 任务中调用 `$playwright`、`$gh-fix-ci`、`$frontend-design`。保存到仓库不会自动安装进安卓 Dot，也不会自动在其他仓库加载。

Playwright 依赖 Node.js/npm，首次实际运行时 `npx` 可能安装 `@playwright/cli`。CI 排错需要 Python 3 和已授权的 GitHub CLI。前端设计技能只含说明。收录不会运行脚本、安装依赖或授予额外权限。

[Codex 项目技能指南](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
