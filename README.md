# Confluence/Jira/Figma Workflow

A Claude Code skill that turns Figma designs into PRD documents, automatically creating Confluence pages (with screenshots) and Jira issues — all through an interactive step-by-step flow.

[中文说明](#中文说明)

---

## What It Does

```
Figma Design → PRD Document → Confluence Page + Jira Issue
```

1. **Reads Figma designs** — browse projects or paste a URL, select frames
2. **Generates PRD** — with screenshots and product descriptions for each frame
3. **Creates Confluence page** — with embedded images, under a directory you choose
4. **Creates Jira issue** — linked to an Epic, with the PRD as a comment

## Installation

### 1. Copy the skill

```bash
mkdir -p ~/.claude/skills/confluence-jira-figma-workflow
cp SKILL.md ~/.claude/skills/confluence-jira-figma-workflow/
```

### 2. Install MCP dependencies (optional — the skill will guide you)

```bash
# Jira/Confluence MCP
curl -LsSf https://astral.sh/uv/install.sh | sh
claude mcp add -e JIRA_URL=https://yourcompany.atlassian.net \
  -e JIRA_USERNAME=you@company.com \
  -e "JIRA_API_TOKEN=your_token" \
  -e CONFLUENCE_URL=https://yourcompany.atlassian.net/wiki \
  -e CONFLUENCE_USERNAME=you@company.com \
  -e "CONFLUENCE_API_TOKEN=your_token" \
  -s user mcp-atlassian -- ~/.local/bin/uvx mcp-atlassian

# Figma (use X-Figma-Token, NOT Authorization: Bearer)
claude mcp add --transport http -s user figma https://mcp.figma.com/mcp \
  --header "X-Figma-Token: your_figma_token"
```

**Don't have tokens yet?** No worries — the skill walks you through getting them on first run.

### 3. Use it

```
/confluence-jira-figma-workflow
```

Or just say: "help me write a PRD from this Figma design"

## Features

- **Interactive directory browsing** — tree-style preview with up to 5 child items per folder
- **Back navigation** — every step has a "go back" option
- **Figma browsing** — paste a URL or browse Project → Page → Section → Frame
- **Auto MCP setup** — detects missing connections and guides you through setup with clear instructions
- **Fallback to REST API** — works even if MCP tools aren't registered in the current session
- **Screenshot export** — exports Figma frames as PNG and embeds them in Confluence

## Directory Preview

When browsing Confluence or Figma, each folder shows a tree preview of its contents:

```
A) 📂 User Profile v2
   ├ Settings Page
   ├ Avatar Upload
   ├ Privacy Controls
   ├ Account Linking
   └ ...5 child pages total
B) 📂 Search Improvements
   ├ Autocomplete
   ├ Filters
   └ Ranking Algorithm
C) 📄 Notification System (no children)
```

## Where to Get Tokens

| Service | Where to get it |
|---------|----------------|
| **Atlassian API Token** | https://id.atlassian.com/manage-profile/security/api-tokens |
| **Figma Personal Access Token** | Figma → Avatar → Settings → Security → Personal access tokens → Generate new token (enable **File content: Read** scope) |

---

## Example

See [EXAMPLE.md](./EXAMPLE.md) for a complete walkthrough of the entire flow.

---

## 中文说明

### 这是什么

一个 Claude Code 技能，将 Figma 设计稿自动转化为 PRD 文档，创建 Confluence 页面（含截图）和 Jira Issue。全程通过交互式选项引导，无需手动操作。

### 流程

```
Figma 设计稿 → PRD 文档 → Confluence 页面 + Jira Issue
```

1. **读取 Figma 设计** — 浏览项目或粘贴 URL，选择 Frame
2. **生成 PRD** — 每张截图配产品说明
3. **创建 Confluence 页面** — 内嵌图片，支持逐级选择目录
4. **创建 Jira Issue** — 挂载到长篇故事（Epic），PRD 作为评论

### 安装

```bash
mkdir -p ~/.claude/skills/confluence-jira-figma-workflow
cp SKILL.md ~/.claude/skills/confluence-jira-figma-workflow/
```

首次运行时会自动引导你配置 Jira/Confluence 和 Figma 的连接。

### 使用

```
/confluence-jira-figma-workflow
```

或直接说："帮我把这个 Figma 设计写成 PRD"

### 特性

- **树状目录预览** — 每个文件夹展示最多 5 个子项
- **支持回退** — 每一步都有"返回上一步"选项
- **Figma 逐级浏览** — 项目 → 页面 → Section → Frame
- **自动检测 MCP** — 已连接的跳过，缺失的引导安装（附带清晰的 token 获取步骤）
- **REST API 兜底** — MCP 工具未注册时自动切换到 curl 调用
- **截图自动嵌入** — 导出 Figma Frame 为 PNG 并嵌入 Confluence

### Token 获取地址

| 服务 | 获取地址 |
|------|---------|
| **Atlassian API Token** | https://id.atlassian.com/manage-profile/security/api-tokens |
| **Figma Personal Access Token** | Figma → 头像 → Settings → Security → Personal access tokens → Generate new token（勾选 **File content: Read**） |

---

## License

MIT
