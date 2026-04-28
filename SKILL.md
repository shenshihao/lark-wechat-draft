---
name: lark-wechat-draft
version: 1.1.0
description: "将飞书云文档同步到微信公众号草稿箱。当用户需要把飞书文档发布到微信公众号、创建图文消息草稿、将文档内容迁移到微信公众号时使用。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# lark-wechat-draft

飞书文档同步到微信公众号草稿箱的 Skill，支持多种微信公众号美化主题，**AI 自动生成封面**。

## 核心优化（v1.1）

| 优化项 | 说明 |
|-------|------|
| **封面自动生成** | `--cover` 参数可选，省略时自动使用 MiniMax AI 生成 |
| **主题自动建议** | 根据文档内容（代码/教程/随笔）自动建议最合适的主题 |
| **命令简化** | 最小化命令：`wechat-draft +sync "URL"` |

## 前置条件

### 1. 飞书配置

先阅读 [`../lark-shared/SKILL.md`](../lark-shared/SKILL.md) 了解飞书认证和全局参数。

### 2. 微信公众号配置

需要配置微信公众号的凭证。首次使用前需要提供：

- **AppID**: 微信公众号应用 ID
- **AppSecret**: 微信公众号应用密钥

### 3. AI 封面生成

本 Skill 集成 MiniMax text_to_image API，**自动生成封面图片**，无需用户准备。

- API 已配置在 Claude Code 环境
- 支持渐变背景、科技风格插画
- 无文字，纯装饰性设计

## 同步流程

```
飞书文档 (lark-doc +fetch)
    ↓ 获取 markdown 内容
内容分析 → 自动建议主题
    ↓
AI 封面生成（可选）
    ↓
格式转换 (Markdown → HTML + 主题样式)
    ↓
微信公众号草稿API (Draft API)
    ↓
微信公众号草稿箱
```

## 使用示例

### 最小化用法（推荐）

```bash
# 封面和主题全部自动处理
wechat-draft +sync --doc "https://xxx.feishu.cn/docx/Z1Fjxxxx"
```

### 指定主题

```bash
wechat-draft +sync --doc "URL" --theme spring-fresh
```

### 使用自定义封面

```bash
wechat-draft +sync --doc "URL" --cover "./my-cover.png"
```

### 完整参数

```bash
wechat-draft +sync \
  --doc "<飞书文档URL>" \
  --cover "<本地图片路径>" \
  --author "<作者>" \
  --title "<标题>" \
  --theme <autumn-warm|spring-fresh|ocean-calm> \
  --dry-run
```

## 主题自动建议

系统会根据文档内容自动选择最合适的主题：

| 内容特征 | 建议主题 | 示例 |
|---------|---------|------|
| 代码/教程/技术类 | `spring-fresh` | npm 安装、FFmpeg 使用 |
| 产品/发布/专业类 | `ocean-calm` | 更新日志、技术方案 |
| 感悟/随笔/生活类 | `autumn-warm` | 年度总结、日常分享 |
| 默认 | `autumn-warm` | 其他场景 |

## AI 封面生成

当省略 `--cover` 参数时，系统自动：

1. 获取文档标题
2. 根据主题生成配套 prompt
3. 调用 MiniMax text_to_image
4. 下载并使用生成的封面

**封面风格：**
- 渐变背景（配合主题色调）
- 科技风格插画
- 无文字，纯装饰
- 寓意：科技赋能、智能协作

## Shortcuts

| Shortcut | 说明 |
|----------|------|
| [`+config`](references/wechat-auth.md) | 配置微信公众号凭证 (AppID/AppSecret) |
| [`+sync`](references/wechat-draft-sync.md) | 同步飞书文档到微信公众号草稿 |
| [`+format`](references/format-options.md) | 格式转换选项详解 |

## 格式转换

| 飞书格式 | 微信公众号格式 |
|---------|---------------|
| Markdown 标题 | 带主题样式的 H1-H6 |
| Markdown 粗体 | HTML `<strong>` |
| 代码块 | `<pre><code>` 带边框和背景 |
| 表格 | `<table>` 主题化样式 |
| 引用块 | `<blockquote>` 主题背景色 |
| `<lark-table>` | 标准 HTML 表格 |

## 重要说明

- **封面**：省略 `--cover` 时自动生成，也可手动指定
- **主题**：省略 `--theme` 时自动根据内容建议
- **dry-run**：建议先用 `--dry-run` 预览效果
- **认证**：首次使用需配置微信公众号凭证