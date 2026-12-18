# Black Forest Labs FLUX 3 Image 精选提示词与实战工作流

[English](README.md) | [简体中文](README.zh-CN.md)

FLUX 3 Image 在 Plykit 开放纯文生图功能，覆盖 7 大常见画幅（1:1 至 2:3）、PNG/JPEG/WebP 三种输出格式及可选提示词扩写开关（默认关闭）。1K 档位 70 积分起，默认私有存储且失败自动退分。

- **在 Plykit 在线体验 Black Forest Labs FLUX 3 Image**：https://plykit.ai/zh/flux-3?utm_source=github&utm_medium=readme&utm_campaign=batch1b_model_repo
- **Plykit 当前开放模式**：`text-to-image`
- **积分与计费说明**：1K 档位 70 积分（2K 档位 105 积分），支持 7 种常用画幅 — 新号赠 120 体验积分可直接实测 1K 成片。

> 提示：在 iOS 应用内浏览器（WebView）中打开时，请切换至 Safari / Chrome 或使用邮箱验证码登录。

## 已验证提示词索引（共 4 条）

| ID | 提示词标题 | 模式 | 文件 |
|---|---|---|---|
| `flux-3-qs-1` | 手冲咖啡侧逆光静物 | `text-to-image` | [查看提示词](prompts/flux-3-qs-1.md) |
| `flux-3-qs-2` | 自然生态毛发微距 | `text-to-image` | [查看提示词](prompts/flux-3-qs-2.md) |
| `flux-3-qs-3` | 宽屏极简氛围底图 | `text-to-image` | [查看提示词](prompts/flux-3-qs-3.md) |
| `flux-3-qs-4` | 85mm 北向窗光人像 | `text-to-image` | [查看提示词](prompts/flux-3-qs-4.md) |

## Agent Skill

面向 AI 助手的精简规格与边界说明见 [`skills/flux-3/SKILL.md`](skills/flux-3/SKILL.md)。

## 能力边界与独立声明

Plykit 提供独立在线入口，与 Black Forest Labs 无隶属关系。当前预设仅支持纯文生图（不接收参考图、提示词上限 1,500 字节、单次出 1 张）；参考图改图请切至 /flux-2 或 /nano-banana-3。

Plykit 为独立多模型在线调用平台，与 Black Forest Labs 无隶属或官方背书关系。如有反馈或署名沟通，请联系 `hello@plykit.ai`。
