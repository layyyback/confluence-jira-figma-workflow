---
name: confluence-jira-figma-workflow
description: |
  Confluence/Jira/Figma workflow — PRD pipeline. Reads Figma design frames,
  generates PRD with screenshots, creates Confluence page and Jira issue.
  Use when asked to "write PRD from Figma", "create Jira from design",
  "figma to jira", "design to PRD", "create PRD", or "confluence jira figma".
  Proactively suggest when user shares a Figma link and mentions Jira/Confluence.
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - Edit
  - AskUserQuestion
  - WebFetch
  - mcp__mcp-atlassian__jira_search
  - mcp__mcp-atlassian__jira_get_issue
  - mcp__mcp-atlassian__jira_create_issue
  - mcp__mcp-atlassian__jira_add_comment
  - mcp__mcp-atlassian__confluence_search
  - mcp__mcp-atlassian__confluence_get_page
  - mcp__mcp-atlassian__confluence_get_page_children
  - mcp__mcp-atlassian__confluence_create_page
  - mcp__mcp-atlassian__confluence_update_page
  - mcp__mcp-atlassian__confluence_upload_attachments
---

# Confluence/Jira/Figma Workflow — PRD Pipeline

将 Figma 设计稿转化为 PRD 文档，自动创建 Confluence 页面（含截图）和 Jira issue。

---

## 全局规则：回退支持

**每一个 AskUserQuestion 都必须包含一个 "⬆️ 返回上一步" 选项**（除了 Phase 0 的 MCP 检查）。

当用户选择回退时：
- 回到上一个 AskUserQuestion 重新展示选项
- 保留之前已确认的选择（只回退一步，不清空全部）
- 如果在 Phase 2 回退到 Phase 1，重新展示 Phase 1 的最后一个问题

---

## 全局规则：目录预览

**展示目录选项时，为每个文件夹/页面附带最多 5 个子项预览**，帮助用户判断内容。

格式（树状，第 6 行用 `...` 省略）：
```
A) 📂 User Profile v2
   ├ Settings Page
   ├ Avatar Upload
   ├ Privacy Controls
   ├ Account Linking
   └ ...共 5 个子页面
B) 📂 Search Improvements
   ├ Autocomplete
   ├ Filters
   └ Ranking Algorithm
C) 📄 Notification System（无子页面）
```

实现方式：展示父级列表时，对每个文件夹/页面并行调用 `confluence_get_page_children`（limit=5），将子项标题拼接为预览行。无子页面的标注"无子页面"。

---

## Phase 0: MCP 环境检查

运行 `claude mcp list` 检查连接状态。

```bash
claude mcp list 2>&1
```

根据输出判断每个 MCP 的状态，**只对缺失或失败的 MCP 执行安装引导**：

### 0.1 mcp-atlassian

**如果已连接（✓ Connected）：** 跳过，告知用户 "Jira/Confluence ✅ 已连接"。

**如果缺失或失败：** 引导安装。通过 AskUserQuestion：

> 🔧 需要配置 Jira/Confluence 连接（mcp-atlassian）。
>
> **第 1 步：** 请提供你的 Atlassian 站点 URL
> 格式：`https://你的公司.atlassian.net`

收到 URL 后，继续问邮箱：

> **第 2 步：** 请提供你的 Atlassian 登录邮箱

收到邮箱后，引导获取 API Token：

> **第 3 步：** 需要一个 API Token。请按以下步骤获取：
>
> 1. 打开 https://id.atlassian.com/manage-profile/security/api-tokens
> 2. 点击 **Create API token**
> 3. 名称随便填（比如 "claude-code"）
> 4. 点击 **Create**，复制生成的 token
>
> 把 token 粘贴给我。

收到后执行安装：

```bash
which ~/.local/bin/uvx 2>/dev/null || curl -LsSf https://astral.sh/uv/install.sh | sh

claude mcp add \
  -e JIRA_URL={URL} \
  -e JIRA_USERNAME={EMAIL} \
  -e "JIRA_API_TOKEN={TOKEN}" \
  -e CONFLUENCE_URL={URL}/wiki \
  -e CONFLUENCE_USERNAME={EMAIL} \
  -e "CONFLUENCE_API_TOKEN={TOKEN}" \
  -s user \
  mcp-atlassian \
  -- ~/.local/bin/uvx mcp-atlassian
```

安装后提示：**需要重启 Claude Code 才能使 MCP 工具生效。** 但本 skill 可通过 REST API fallback 继续运行，无需立即重启。

### 0.2 Figma

**如果已连接（✓ Connected）：** 跳过，告知用户 "Figma ✅ 已连接"。

**如果缺失或 Needs authentication：** 引导配置。

先检查是否已有可用 token（从之前的 MCP 配置中提取）：

```bash
claude mcp get figma 2>&1
```

如果能提取到 `X-Figma-Token` header 值，用它验证：

```bash
curl -s -H "X-Figma-Token: {TOKEN}" "https://api.figma.com/v1/me"
```

如果验证成功，直接使用该 token，无需再问用户。

如果没有 token 或验证失败，引导用户获取：

> 🔧 需要配置 Figma 连接。请按以下步骤获取 Personal Access Token：
>
> 1. 打开 Figma，点击左上角 **头像**
> 2. 进入 **Settings**
> 3. 滚动到 **Personal access tokens** 部分
> 4. 点击 **Generate new token**
> 5. 名称随便填，**Expiration** 建议选 "No expiration"
> 6. **Scopes** 部分：勾选 **File content → Read**
> 7. 点击 **Generate**，**立刻复制** token（只显示一次！）
>
> 或者直接打开：https://www.figma.com/developers/api#access-tokens
>
> 把 token 粘贴给我。

收到后验证：

```bash
curl -s -H "X-Figma-Token: {TOKEN}" "https://api.figma.com/v1/me"
```

**错误处理：**
- `403 Invalid token` → "Token 无效，请重新生成。确保复制完整，token 以 `figd_` 开头。"
- `403 ... requires the file_content:read scope` → "Token 缺少权限。请重新生成并勾选 **File content: Read** scope。"
- 返回用户信息 → "Figma ✅ 验证成功（{handle}）"

验证通过后配置 MCP 并设置环境变量：

```bash
claude mcp remove figma -s user 2>/dev/null
claude mcp add --transport http -s user figma https://mcp.figma.com/mcp \
  --header "X-Figma-Token: {TOKEN}"
export FIGMA_TOKEN="{TOKEN}"
```

**重要：** Figma API 使用 `X-Figma-Token` header，不是 `Authorization: Bearer`。

### 0.3 MCP 工具 Fallback

检查 MCP 工具是否注册到当前会话（尝试 ToolSearch）。如果不可用，本 skill 通过 REST API（curl）完成所有操作，功能完全等价。

### 0.4 环境就绪确认

展示环境状态摘要：

```
🔌 环境状态：
  Jira/Confluence: ✅ 已连接 (MCP 工具可用 / REST API fallback)
  Figma: ✅ 已连接 ({user_handle})
```

---

## Phase 1: 选择 Figma 设计稿

支持两种输入方式：**粘贴 URL** 或 **逐级浏览**。

通过 AskUserQuestion 询问：

> 📐 请提供 Figma 设计稿：
>
> A) 粘贴 Figma URL — 直接输入设计稿链接
> B) 浏览 Figma 项目 — 从项目列表中逐级选择
> C) 跳过 Figma — 不读取设计稿，手动写 PRD 内容

### 方式 A：粘贴 URL

用户在 Other 中粘贴 URL，从中解析：
- `fileKey` — `/design/{fileKey}/` 部分
- `nodeId` — `node-id=` 参数（格式 `XXXXX-YYYY`，API 中用 `XXXXX:YYYY`）

如果 URL 中没有 `node-id`，获取文件页面列表让用户选择（见 1.1）。

### 方式 B：逐级浏览 Figma

#### 1.0 选择 Figma 项目/文件

列出用户最近的文件：

```bash
curl -s -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/me/files?limit=10"
```

如果 API 不支持文件列表，让用户提供 team/project ID 或直接输入文件 URL。

#### 1.1 选择 Page

获取文件中的 Pages：

```bash
curl -s -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/files/{fileKey}?depth=1"
```

展示 Pages 列表，每个 page 附带前 5 个子节点预览：

```
📐 文件：{fileName}

Pages：
A) 📄 ✅ Explorer
   ├ dark mode
   ├ light mode
   ├ explorer home
   ├ block details
   └ ...共 12 个子节点
B) 📄 🚧 Enable Trading
   ├ Frame A
   ├ Frame B
   └ Frame C
C) 📄 🚧 Connect wallet 二合一
   ├ connect wallet - dark
   ├ connect wallet - light
   └ ...共 4 个子节点
D) ⬆️ 返回上一步
```

#### 1.2 选择 Section / Frame

用户选择 page 后，列出 page 内的顶层节点（SECTION、FRAME）：

```bash
curl -s -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/files/{fileKey}/nodes?ids={pageId}&depth=2"
```

展示时附带子节点预览：

```
📐 Page: Dashboard

Sections:
A) 📂 Dark Mode Update - 0315
   ├ Settings Panel
   ├ Theme Preview
   ├ Toggle Animation
   ├ Color Palette
   └ ...共 8 个子节点
B) 📂 Responsive Redesign - 0310
   ├ Mobile Layout
   ├ Tablet Layout
   ├ Desktop Layout
   ├ Breakpoints
   └ ...共 6 个子节点
C) 📂 Accessibility Improvements
D) ⬆️ 返回上一步
E) ✅ 选择整个 Page
```

可继续向下浏览直到用户确认选择。

### 1.3 确认 Frame 选择

用户确认节点后，获取完整节点树（depth=5）：

```bash
curl -s -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/files/{fileKey}/nodes?ids={nodeId}&depth=5"
```

解析节点树，展示关键 frame 列表：

> 我在这个节点中找到了以下设计内容：
> 1. Frame A: {描述}
> 2. Frame B: {描述}
> ...
>
> A) 全部包含 — 这些 frame 都写进 PRD
> B) 让我选择 — 指定哪些 frame 需要包含
> C) 补充说明 — 我来补充产品背景（在 Other 中输入）
> D) ⬆️ 返回上一步

**必须等用户确认/补充产品说明后再继续。** 用户的描述是 PRD 中最重要的输入。

### 1.4 导出设计截图

识别出需要的 frame 后，批量导出：

```bash
curl -s -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/images/{fileKey}?ids={id1},{id2},...&format=png&scale=2"
```

下载所有图片到 `/tmp/figma-prd-exports/`：

```bash
mkdir -p /tmp/figma-prd-exports
# 并行下载所有图片
curl -s -o /tmp/figma-prd-exports/{name}.png "{imageUrl}" &
...
wait
```

---

## Phase 2: 选择 Confluence 目录

### 2.1 选择 Space

列出可用 spaces，通过 AskUserQuestion 展示：

```
请选择 Confluence Space：
A) ENG — Engineering
B) PROD — Product
C) ⬆️ 返回上一步（回到 Figma 选择）
```

### 2.2 逐级浏览目录

确定 space 后，从根页面开始逐级浏览。

**每一级都要：**
1. 获取当前页面的子页面列表
2. 对每个子页面，并行获取其子项（limit=5）作为预览
3. 展示带预览的目录

展示格式：

```
📁 当前位置：PROD / Web App / User Profile v2

子页面：
A) 📂 Settings Page
   ├ Theme Config
   ├ Language Options
   ├ Notification Prefs
   ├ Data Export
   └ ...共 6 个子页面
B) 📂 Avatar Upload
   ├ Crop Tool
   ├ Format Support
   └ Size Limits
C) 📄 Privacy Controls（无子页面）
D) 📄 Account Linking（无子页面）
E) ⬆️ 返回上级目录
F) ✅ 就放在当前位置（User Profile v2 下）
```

如果子页面超过 4 个，分页展示（每页 4 个 + 返回 + 确认），或在 question 文本中列出全部、options 只放关键选择。

重复展示直到用户选择 ✅ 确认位置。记录 `parent_id`。

### 2.3 确认页面标题

```
页面标题是什么？
A) {根据 Figma 设计自动推荐的标题}
B) 自定义（在 Other 中输入）
C) ⬆️ 返回上一步
```

---

## Phase 3: 选择 Jira 长篇故事

### 3.1 选择项目

列出最近使用的项目：

```
请选择 Jira 项目：
A) WEB — Web App
B) MOB — Mobile App
C) ⬆️ 返回上一步
```

### 3.2 选择长篇故事（Epic）

用 JQL 搜索项目中的长篇故事，**附带子任务数量预览**：

```bash
# JQL: project = {KEY} AND issuetype = 长篇故事 ORDER BY updated DESC
```

展示：

```
请选择要挂载的长篇故事：
A) WEB-450 — User Profile Revamp
   └ 24 个子任务，最近更新：2026-03-27
B) WEB-380 — Settings & Preferences
   └ 12 个子任务，最近更新：2026-03-25
C) 不挂载长篇故事
D) ⬆️ 返回上一步
```

### 3.3 确认 Issue 信息

```
即将创建 Jira Issue：
  项目：{PROJECT}
  类型：任务
  标题：{自动推荐的标题}
  父级：{EPIC_KEY} — {EPIC_SUMMARY}

A) ✅ 确认创建
B) 修改标题（在 Other 中输入新标题）
C) ⬆️ 返回上一步
```

---

## Phase 4: 生成 PRD

根据以下输入生成 PRD：

1. **Figma 节点树结构**（Phase 1 解析的）
2. **用户的产品说明**（Phase 1 中用户补充的）
3. **设计截图**（Phase 1 导出的）

### PRD 模板

```markdown
# PRD：{标题}

## 背景
- **Figma 设计稿**：[链接]({figma_url})
- **Jira**：[{issue_key}]({jira_url})（父级：{epic_key} {epic_summary}）

{用户提供的产品背景描述}

## 设计变更

### 1. {变更项1标题}

{截图1}

**产品说明：**{基于 Figma 节点结构 + 用户补充，描述该截图展示的功能}

### 2. {变更项2标题}

{截图2}

**产品说明：**{...}

...（每个关键 frame 一个小节，每个截图都要有产品说明）

## 交互细节

{从 Figma 节点中提取的交互逻辑：文案、状态流转、边界情况}

## 适配

- Dark mode {✅/❌}
- Light mode {✅/❌}
- H5 移动端 {✅/❌}

## 依赖

{识别出的技术/业务依赖}
```

**关键规则：**
- 每张截图都必须有对应的**产品说明**段落
- 产品说明要基于 Figma 节点结构（文本内容、组件层级）+ 用户补充的背景
- 不要编造用户没有提到的功能逻辑
- 适配情况从 Figma 中检测（是否存在 light section、H5 frame 等）

---

## Phase 5: 创建 Confluence 页面

### 5.1 创建页面

使用 MCP 工具 `confluence_create_page`，参数：
- `space_key`: Phase 2 选择的
- `title`: Phase 2 确认的
- `parent_id`: Phase 2 选择的
- `content`: Phase 4 生成的 PRD（先用简版，不含图片）
- `content_format`: `markdown`

### 5.2 上传截图

使用 MCP 工具 `confluence_upload_attachments`：
- `content_id`: 刚创建的页面 ID
- `file_paths`: `/tmp/figma-prd-exports/` 下所有图片

### 5.3 更新页面（嵌入图片）

使用 MCP 工具 `confluence_update_page`，用 `storage` 格式重新写入内容，将图片以 Confluence 附件方式嵌入：

```html
<ac:image ac:width="600"><ri:attachment ri:filename="{filename}"/></ac:image>
```

每张图片后面紧跟 `<p><strong>产品说明：</strong>...</p>`。

---

## Phase 6: 创建 Jira Issue

### 6.1 创建 Issue

使用 MCP 工具 `jira_create_issue`：
- `project_key`: Phase 3 选择的
- `summary`: Phase 3 确认的标题
- `issue_type`: `任务`（或根据项目配置使用 `Task`）
- `description`: PRD 摘要（2-3 句话概括）
- `additional_fields`: `{"parent": "{EPIC_KEY}"}` （如果选了长篇故事）

### 6.2 添加 PRD 评论

使用 MCP 工具 `jira_add_comment`：
- `issue_key`: 刚创建的 issue key
- `body`: 完整 PRD 内容（Markdown 格式），开头包含 Confluence 页面链接

---

## Phase 7: 完成报告

向用户展示完成摘要：

```
✅ 全部完成！

📄 Confluence PRD: {confluence_url}
   位置: {space} / {parent_page} / {new_page}

🎫 Jira Issue: {issue_key} — {summary}
   父级: {epic_key} — {epic_summary}
   链接: {jira_url}

📎 已上传 {N} 张设计截图到 Confluence
📝 PRD 已添加到 Jira 评论
```

---

## 重要规则

- **回退支持：** 每个选择步骤都包含 "⬆️ 返回上一步" 选项
- **目录预览：** 展示文件夹/页面时附带最多 5 个子项预览
- **MCP 优先：** 优先使用 MCP 工具，不可用时自动 fallback 到 REST API（curl）
- **已有 MCP 跳过：** 已连接的 MCP 不再引导安装，直接跳过
- **安装引导清晰：** 需要用户获取 token/key 时，提供完整的步骤和链接
- **逐步交互：** 每个 Phase 的选择都通过 AskUserQuestion 确认，不要跳过
- **不要编造：** PRD 内容基于 Figma 节点结构和用户输入，不编造功能逻辑
- **截图必须有说明：** 每张 Figma 截图都必须配产品说明
- **Token 安全：** Figma token 和 Atlassian token 只在当前会话使用，不写入项目文件
- **Figma 灵活输入：** 支持粘贴 URL 和逐级浏览两种方式选择设计稿
