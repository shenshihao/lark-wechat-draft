# wechat-draft +format（格式转换选项详解）

## 主题系统

本 Skill 集成了 [wechat-studio](file:///C:/software/wechat-studio/SKILL.md) 的主题系统，提供专业微信公众号排版。

### 可用主题

#### autumn-warm（秋日暖光）- 默认主题

```
背景色: #faf9f5（米白）
主色调: #d97758（暖橙）
文字色: #4a413d（深棕）
引用背景: #fef4e7（浅橙）
```

**特点：**
- 温暖的橙色调
- 卡片式布局，带阴影
- 适合：情感故事、生活随笔

#### spring-fresh（春日清新）

```
背景色: #f0fdf4（浅绿）
主色调: #22c55e（绿色）
文字色: #166534（深绿）
引用背景: #dcfce7（浅绿）
```

**特点：**
- 清爽的绿色调
- 简洁现代风格
- 适合：科技教程、干货分享

#### ocean-calm（海洋静谧）

```
背景色: #f0f9ff（浅蓝）
主色调: #3b82f6（蓝色）
文字色: #1e3a5f（深蓝）
引用背景: #e0f2fe（浅蓝）
```

**特点：**
- 沉稳的蓝色调
- 专业商务风格
- 适合：专业文章、知识输出

---

## 各主题渲染效果

### 标题样式

#### autumn-warm

```html
<!-- H1: 大标题居中 -->
<h1 style="font-size: 22px; font-weight: 700; color: #d97758; text-align: center;">标题</h1>

<!-- H2: 带左侧图标和下划线 -->
<h2 style="font-size: 18px; font-weight: 700; color: #d97758; border-bottom: 1px dashed rgba(0,0,0,0.15);">
  <span>▶</span> 标题
</h2>

<!-- H3: 带底部边框 -->
<h3 style="font-size: 16px; font-weight: 700; color: #c06b4d; border-bottom: 2px solid #d97758;">标题</h3>
```

#### spring-fresh

```html
<!-- H1: 大标题居中 -->
<h1 style="font-size: 22px; font-weight: 700; color: #22c55e; text-align: center;">标题</h1>

<!-- H2: 带左侧图标 -->
<h2 style="font-size: 18px; font-weight: 700; color: #22c55e; border-bottom: 1px dashed rgba(0,0,0,0.15);">
  <span>▶</span> 标题
</h2>
```

#### ocean-calm

```html
<!-- H1: 大标题居中 -->
<h1 style="font-size: 22px; font-weight: 700; color: #3b82f6; text-align: center;">标题</h1>

<!-- H2: 带左侧图标 -->
<h2 style="font-size: 18px; font-weight: 700; color: #3b82f6; border-bottom: 1px dashed rgba(0,0,0,0.15);">
  <span>▶</span> 标题
</h2>
```

---

### 代码块样式

所有主题使用统一的代码块样式：

```html
<pre style="
  font-family: 'Courier New', Courier, monospace;
  background-color: #f6f8fa;
  border: 1px solid rgba(0,0,0,0.08);
  border-radius: 6px;
  padding: 12px 16px;
  overflow-x: auto;
  margin: 16px 0;
">
  <code style="font-size: 14px; line-height: 1.6; color: #24292e;">
    // 代码内容
  </code>
</pre>
```

---

### 引用块样式

```html
<!-- autumn-warm -->
<blockquote style="
  background-color: #fef4e7;
  border-left: 5px solid #d97758;
  box-shadow: inset 0 0 12px rgba(0,0,0,0.04);
  margin: 16px 0;
  padding: 12px 16px;
  border-radius: 0 8px 8px 0;
">
  引用内容
</blockquote>

<!-- spring-fresh -->
<blockquote style="
  background-color: #dcfce7;
  border-left: 5px solid #22c55e;
  ...
">
  引用内容
</blockquote>

<!-- ocean-calm -->
<blockquote style="
  background-color: #e0f2fe;
  border-left: 5px solid #3b82f6;
  ...
">
  引用内容
</blockquote>
```

---

### 表格样式

```html
<table style="width: 100%; border-collapse: collapse; margin: 16px 0;">
  <thead>
    <tr>
      <th style="
        background-color: #fef4e7;  /* 主题色背景 */
        padding: 8px 12px;
        border: 1px solid rgba(0,0,0,0.08);
        font-weight: 700;
      ">表头</th>
    </tr>
  </thead>
  <tbody>
    <td style="
      padding: 8px 12px;
      border: 1px solid rgba(0,0,0,0.08);
    ">内容</td>
  </tbody>
</table>
```

---

## 微信公众号不支持的元素

以下元素在微信公众号中会失效或被移除：

| 元素 | 说明 | 建议 |
|------|------|------|
| `<script>` | JavaScript 代码 | 不使用 |
| `<style>` | CSS 样式 | 使用行内样式 |
| `<iframe>` | 嵌入框架 | 不使用 |
| 复杂表格合并单元格 | 部分客户端不支持 | 简化表格 |
| 视频/音频直接嵌入 | 需要使用微信素材 | 使用微信视频号链接 |

---

## wechat-studio 主题文件位置

主题 YAML 文件位于：
```
C:\software\wechat-studio\themes\
├── autumn-warm.yaml
├── spring-fresh.yaml
├── ocean-calm.yaml
└── custom.yaml
```

如需自定义主题，可以修改对应的 YAML 文件。