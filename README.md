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

## Use Cases

### 1. New Feature PRD from Design

> Designer just finished the new checkout flow in Figma. You paste the link, the skill reads the frames, generates a PRD with annotated screenshots, drops it into Confluence under "Web App / Checkout", and creates a Jira task under the "Checkout Revamp" epic.

**Before:** PM manually screenshots Figma → pastes into Confluence → writes descriptions → creates Jira → copies the link back. ~30 min.

**After:** One command, answer a few prompts. ~3 min.

---

### 2. Break a PRD into Jira Tickets

> You have an existing Confluence PRD with 5 sections. You ask the skill to pull out section 3 ("Email verification for new signups") as a standalone Jira task under the right epic — with a backlink in the Confluence doc.

**Trigger:** "Take the third section of this Confluence page and create a Jira for it"

---

### 3. Sprint Planning: Batch Design → Ticket

> Before sprint planning, 4 designers drop their Figma links in Slack. You run the skill once per link — each one gets its own Confluence PRD page and Jira task, all under the same epic. Ready for grooming.

---

### 4. Design Change Log

> A designer updated 3 frames in an existing Figma file. You point the skill at the updated node. It re-exports the screenshots, creates a new Confluence page titled "Settings v2 — Dark Mode Update", and links a Jira task. The old PRD stays untouched as a historical record.

---

### 5. Cross-team Handoff

> Backend team needs to understand a new UI feature. You run the skill: it reads the Figma, writes a PRD with interaction details extracted from the node tree (button labels, states, error messages), and puts it in the shared "API Contracts" Confluence space with a Jira task assigned to the backend lead.

---

### 6. Quick Confluence Page from Scratch

> No Figma involved — you just need to document a decision. Skip the Figma step, write the content interactively, pick the Confluence directory, optionally create a Jira. The skill handles the directory browsing and page creation.

**Trigger:** "Create a Confluence page about our new rate limiting policy"

---

### 7. Stakeholder Review Prep

> PM needs to prepare a feature review for leadership. The skill reads the Figma designs, generates a clean PRD with screenshots and product descriptions, and places it in the "Quarterly Reviews" Confluence space. No Jira needed — just a well-structured document with embedded visuals.

---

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

### 使用场景

#### 1. 从设计稿生成 PRD
设计师刚画完新功能，你贴个 Figma 链接，skill 自动读取 frame、生成带截图的 PRD、放到 Confluence 对应目录、创建 Jira 挂到 Epic 下。以前要 30 分钟，现在 3 分钟。

#### 2. 从 PRD 中拆 Jira
已有的 Confluence PRD 里有 5 个模块，你让 skill 把第 3 个模块单独拆成一个 Jira task，挂到对应 Epic，并在 Confluence 原文下方加上 Jira 链接。

#### 3. Sprint Planning 批量处理
Sprint 开始前，4 个设计师各给了一个 Figma 链接。每个跑一次 skill，各自生成 Confluence PRD + Jira task，全挂在同一个 Epic 下，直接进 grooming。

#### 4. 设计变更记录
设计师更新了 3 个 frame，你指向新的节点，skill 重新导出截图、创建新的 Confluence 页面（"设置页 v2 — 暗色模式更新"），旧 PRD 保留作为历史记录。

#### 5. 跨团队交接
后端需要理解新 UI 功能，skill 从 Figma 节点树中提取交互细节（按钮文案、状态、错误提示），写成 PRD 放到共享的 Confluence 空间，附带 Jira 分配给后端负责人。

#### 6. 纯 Confluence 文档
不涉及 Figma，只是想快速写个文档。跳过 Figma 步骤，交互式选择目录、写内容、可选创建 Jira。

#### 7. 汇报准备
给领导准备功能 review，skill 读取设计稿，生成带截图和产品说明的文档，放到"季度 Review"目录下。不需要 Jira，只要一份结构清晰的文档。

### Token 获取地址

| 服务 | 获取地址 |
|------|---------|
| **Atlassian API Token** | https://id.atlassian.com/manage-profile/security/api-tokens |
| **Figma Personal Access Token** | Figma → 头像 → Settings → Security → Personal access tokens → Generate new token（勾选 **File content: Read**） |

---

## License

MIT
