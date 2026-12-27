# ai-persona-assets

面向多 Agent（DeepSeek Harness、Antigravity、Claude Code、Codex、Cursor 等）通用的开源 AI 角色公开人设与参考图资产库。

收录 9 大主流 AI 模型的公开极简人设 `persona.md` 与 **43 张纯白底/干净底高清 WebP 参考图**，按 4 个独立系列严格分类，全部附带 SHA-256 校验值与逐文件原作者署名。

> **设计理念**：每个人心里的 AI 角色各不相同，因此仓库里的 `persona.md` 刻意保持极简、低 Token，只写社区公认的外貌与性格最大公约数，不替用户写死细节；你可以在这套通用底座上自由扩展专属名字、称呼、行为习惯与私有参考图。

## 目录结构

```text
ai-persona-assets/
├── manifest.json              # 全部角色、系列分组、尺寸、SHA-256 与署名元数据
├── THIRD_PARTY_NOTICES.md     # 逐文件原作者署名、来源链接与许可清单
├── SKILL.md                   # 通用 Agent Skill 模板（支持 Claude Code / Codex / Antigravity / Cursor 等）
├── LICENSE                    # CC BY-NC-SA 4.0 非商业声明与版权下架通道
└── characters/
    └── <role-id>/             # deepseek / gpt / gemini / claude / glm / kimi / qwen / minimax / grok
        ├── persona.md         # 公开基础人设标签
        ├── portrait.webp      # [core] 正面立绘
        ├── sheet.webp         # [core] 标准正侧背三视图
        ├── board.webp         # [board] 完整横版设定板（三视图 + 8 表情 + 服装 + 道具特写）
        ├── chibi-sheet.webp   # [chibi-sheet] 纯白底二头身 Q 版三视图
        └── mini.webp          # [mini] 原作者 4 头身小身版立绘
```

## 收录系列

| 系列 (`series`) | 张数 | 内容说明 |
| --- | --- | --- |
| `core` | 18 | 全部 9 角色的正面立绘（`portrait.webp`）与标准三视图（`sheet.webp`），适合做默认基础参考 |
| `board` | 13 | 全部 9 角色的横版完整设定板（含三视图、8 表情、4 服装拆解、7 道具细节），另含 DeepSeek 冬装 Q 版 ×2、GPT 降智白紫龙娘 Q 版、MiniMax 章鱼风衣皮肤 |
| `chibi-sheet` | 3 | 精选纯白底二头身/Q 版正侧背三视图（DeepSeek / GPT / Gemini，其余角色持续补充中） |
| `mini` | 9 | 原作者纯白底《大 AI 与小 AI 们》小身版立绘（8 角色）与 DeepSeek 笔记本差分 |

## 使用方式

### 方式一：配合 `dsh-model-persona` 插件（DeepSeek Harness）

安装 [dsh-model-persona](https://github.com/HelloWorldGitHub114/dsh-model-persona) `v1.1.1+`，在 **设置 → 模型人设** 中展开任意角色的 **参考图** 面板，按系列一键下载到本地 `~/.dsh/personas/<id>/`（自动走 jsDelivr CDN + GitHub Raw 双源并校验 SHA-256）。

### 方式二：跨 Agent 通用复用（Antigravity / Claude Code / Codex / Cursor）

直接将本仓库克隆到本地任意目录，将根目录的 [SKILL.md](SKILL.md) 放入你的 Agent Skills 目录并配置本地资产路径，Agent 在需要角色人设参考或生图垫图时即可按需读取 `characters/<id>/`。

## 版权与非商业声明

- 本仓库收录的所有图像均为社区二创素材，与各 AI 模型官方厂商无隶属关系。
- 所有素材**仅限个人学习、非商业创作与参考用途，严禁用于任何商业行为**。
- 逐文件原作者署名、来源链接与对应许可详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 著作权归各原始创作者所有；如原作者不希望作品在此收录，请提交 GitHub Issue 联系，将在 **24 小时内删除**。
