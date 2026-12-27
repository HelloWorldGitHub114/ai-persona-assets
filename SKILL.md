---
name: ai-persona-assets
description: >-
  查询并读取本地 ai-persona-assets 角色人设与参考图库（立绘、三视图、完整设定板、Q 版三视图）。当需要确认 AI 角色外貌细节、为角色作画/生图提供视觉参考底图，或读取某角色的公开基础人设时使用。
---

# AI Persona Assets 通用参考库技能

本技能用于让任意 Agent（Antigravity、Claude Code、Codex、Cursor 等）按需复用同一套本地角色图文参考库，避免各端重复存图或凭文字臆造外貌细节。

## 本地目录定位

按以下顺序定位资产目录（取第一个存在的路径）：

1. 环境变量 `AI_PERSONA_ASSETS_DIR` 指定的目录；
2. 克隆本仓库后的 `characters/` 目录（或 `~/.dsh/personas/`）。

## 按需读取约定

每个角色位于 `<root>/<role-id>/`（可用 ID：`deepseek`、`gpt`、`gemini`、`claude`、`glm`、`kimi`、`qwen`、`minimax`、`grok`）：

- **核对基础设定**：读取 `<role-id>/persona.md`。
- **单人生图底图**：优先引用 `<role-id>/portrait.webp`（干净单人立绘），避免直接把拼图当场景底图导致多角度分格。
- **核对服装/背面/道具细节**：读取 `<role-id>/sheet.webp` 或 `<role-id>/board.webp`（完整设定板，含 8 表情、服装拆解与道具细节）。
- **绘制 Q 版或皮肤变体**：按需读取 `<role-id>/chibi-sheet.webp`、`<role-id>/mini.webp` 或对应皮肤文件（如 `board-winter-chibi-1.webp`、`board-derp-chibi.webp`、`board-octopus.webp`）。

## 许可提醒

所有社区二创参考图仅限个人学习与非商业创作，使用时请保留 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 中登记的原作者署名。
