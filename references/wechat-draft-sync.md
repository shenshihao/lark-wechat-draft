# wechat-draft +sync（同步飞书文档到微信公众号草稿）

## 命令

```bash
# 最小化用法（封面和主题自动处理）
wechat-draft +sync --doc "<飞书文档URL或token>"

# 指定封面图片
wechat-draft +sync --doc "<飞书文档URL或token>" --cover "<本地图片路径>"

# 指定主题
wechat-draft +sync --doc "<飞书文档URL或token>" --theme spring-fresh

# 完整参数
wechat-draft +sync \
  --doc "<飞书文档URL或token>" \
  --cover "<本地图片路径>" \
  --author "<作者名称>" \
  --title "<自定义标题>" \
  --theme <autumn-warm|spring-fresh|ocean-calm> \
  --dry-run
```

## 参数

| 参数 | 必填 | 说明 |
|------|------|------|
| `--doc` | 是 | 飞书文档 URL 或 token（支持 `/docx/` 和 `/wiki/` 链接） |
| `--cover` | **否** | 封面图片本地路径。**省略时自动生成** |
| `--author` | 否 | 作者名称（默认从文档获取或空） |
| `--title` | 否 | 自定义标题（默认使用文档标题） |
| `--theme` | 否 | 主题名称：autumn-warm / spring-fresh / ocean-calm（默认：根据内容自动建议） |
| `--dry-run` | 否 | 预览模式，不实际创建草稿 |

## 核心优化

### 1. 封面图片自动生成

当 `--cover` 参数省略时，系统会自动：
1. 获取文档标题
2. 调用 MiniMax text_to_image 生成封面
3. 下载并使用生成的封面图片

**AI 封面生成特点：**
- 根据选择的主题调整画面风格
- 无文字，纯装饰性插画设计
- 渐变背景，专业科技感
- 寓意：科技赋能、智能协作

**手动封面示例：**
```bash
# 用户提供本地封面
wechat-draft +sync --doc "URL" --cover "./my-cover.png"
```

**自动封面示例：**
```bash
# 省略 cover 参数，自动生成
wechat-draft +sync --doc "URL"
```

### 2. 主题自动建议

系统会根据文档内容自动建议最合适的主题：

| 内容特征 | 建议主题 | 理由 |
|---------|---------|------|
| 含"代码"、"教程"、"技术"、"npm"、"git"、"编程" | `spring-fresh` | 科技教程适合绿色清爽风格 |
| 含"产品"、"发布"、"更新日志"、"专业" | `ocean-calm` | 专业内容适合蓝色沉稳风格 |
| 含"感悟"、"随笔"、"心情"、"生活"、"日记" | `autumn-warm` | 情感内容适合暖色调 |
| 代码块数量 > 3 | `spring-fresh` | 代码密集型内容 |
| 其他默认 | `autumn-warm` | 通用场景 |

**手动指定主题：**
```bash
wechat-draft +sync --doc "URL" --theme spring-fresh
```

## 同步流程

### Step 1: 获取飞书文档内容

```bash
lark-cli docs +fetch --doc "<文档URL>" --format json
```

返回：`title`（标题）、`markdown`（内容）

### Step 2: 内容分析（自动）

系统分析 markdown 内容：
- 关键词检测（代码/教程/技术/生活等）
- 代码块数量统计
- 自动建议主题

### Step 3: 封面处理

**有 --cover 时：**
```bash
node C:/software/wechat-studio/scripts/upload-image.mjs <cover_file>
```

**无 --cover 时（自动生成）：**
```bash
# 调用 MiniMax text_to_image
node C:/software/wechat-studio/scripts/generate-cover.mjs "<标题>" "<主题>"
```

### Step 4: 格式转换

```bash
# 使用 convert-with-tables.mjs 处理 lark-table 和代码块
node C:/software/wechat-studio/scripts/convert-with-tables.mjs \
  <markdown_file> \
  <theme_name> \
  > <output_html>
```

### Step 5: 处理文档图片（如有）

1. 提取 `<image token="xxx"/>` 标签
2. 下载飞书图片
3. 上传到微信
4. 替换占位符

### Step 6: 创建草稿

```bash
node C:/software/wechat-studio/scripts/create-draft.mjs draft.json
```

## 交互确认

系统会在以下情况提示确认：

1. **自动主题建议**：
   > 检测到文档为技术教程类内容，建议使用 `spring-fresh` 主题。是否使用此主题？
   > - 确认：使用建议的主题
   > - 取消：手动选择其他主题

2. **自动封面确认**：
   > 封面图片将自动生成（基于文档标题和主题风格）。是否继续？

3. **dry-run 预览**：
   > 显示转换后的 HTML 预览，确认后创建草稿

## 示例

### 示例 1：最小化命令

```bash
# 全部自动处理
wechat-draft +sync --doc "https://xxx.feishu.cn/docx/VMthDoRE5mUBGmbMXXDn3Z6YcAg"
```

流程：获取文档 → 分析内容 → 建议主题 → 生成封面 → 转换格式 → 创建草稿

### 示例 2：技术教程

```bash
# 自动检测为技术内容，使用 spring-fresh 主题
wechat-draft +sync --doc "https://xxx.feishu.cn/docx/xxx" --theme spring
```

### 示例 3：生活随笔

```bash
# 自动检测为情感内容，使用 autumn-warm 主题
wechat-draft +sync --doc "https://xxx.feishu.cn/docx/xxx"
```

### 示例 4：使用自定义封面

```bash
# 用户提供本地封面
wechat-draft +sync --doc "URL" --cover "./cover.png"
```

### 示例 5：预览模式

```bash
# 不实际创建草稿，只显示预览
wechat-draft +sync --doc "URL" --dry-run
```

## 主题系统

| 主题 | 色调 | 适用场景 |
|------|------|---------|
| `autumn-warm` | 橙红到金黄渐变 | 情感故事、生活随笔、温暖治愈 |
| `spring-fresh` | 绿色清爽 | 科技教程、干货分享、代码密集 |
| `ocean-calm` | 蓝色沉稳 | 专业文章、知识输出、商务风格 |

## 错误处理

| 错误码 | 说明 | 解决方案 |
|--------|------|---------|
| 40001 | access_token 过期 | 重新获取 access_token |
| 40007 | 封面图片格式错误 | 确保是 PNG/JPG/JPEG 格式 |
| 40009 | 图片太大 | 微信限制图片不超过 2MB |
| 44001 | 草稿内容为空 | 检查文档内容是否为空 |

## 相关文件

- `C:/software/wechat-studio/scripts/generate-cover.mjs` - AI 封面生成
- `C:/software/wechat-studio/scripts/convert-with-tables.mjs` - 格式转换
- `C:/software/wechat-studio/scripts/upload-image.mjs` - 图片上传
- `C:/software/wechat-studio/scripts/create-draft.mjs` - 创建草稿