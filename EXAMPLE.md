# Example: Full Workflow Walkthrough

This example shows the complete flow of turning a Figma design into a Confluence PRD + Jira Issue.

---

## Phase 0: MCP Environment Check

```
> /confluence-jira-figma-workflow

🔌 Checking MCP connections...

🔌 Environment Status:
  Jira/Confluence: ✅ Connected (mcp-atlassian)
  Figma: ✅ Connected (rusty@company.com)
```

If a connection is missing, the skill guides you step by step:

```
🔧 Figma needs setup. Follow these steps to get a Personal Access Token:

  1. Open Figma, click your Avatar (top-left)
  2. Go to Settings
  3. Scroll to "Personal access tokens"
  4. Click "Generate new token"
  5. Name: anything (e.g. "claude-code")
  6. Scopes: check "File content → Read"
  7. Click Generate — copy the token immediately (shown only once!)

  Or open: https://www.figma.com/developers/api#access-tokens

  Paste the token here.

> User: figd_abc123...

Figma ✅ Verified (Rusty Rusty)
```

---

## Phase 1: Select Figma Design

```
📐 Please provide a Figma design:

  A) Paste Figma URL
  B) Browse Figma projects
  C) Skip Figma

> User chose: A) Paste URL
> User entered: https://www.figma.com/design/YNx2T8R.../Web?node-id=20964-8669
```

The skill reads the Figma node tree and shows what it found:

```
📐 Found these design elements in the node:

  1. top nav — Navigation bar with connect button
  2. Frame 2121317318 — Wallet dropdown (Privacy mode OFF)
     ├ Wallet address (0x71...2927) + copy button
     ├ Balance info
     ├ Privacy mode (ninja icon + switch OFF)
     ├ View on explorer
     └ Disconnect
  3. Frame 2121317319 — Wallet dropdown (Privacy mode ON)
     ├ Wallet address + copy button
     ├ Balance info
     ├ Privacy mode (ninja icon + switch ON)
     ├ View on explorer
     └ Disconnect

  A) Include all — write all frames into PRD
  B) Let me choose — specify which frames to include
  C) Add context — provide product background (type in Other)
  D) ⬆️ Go back

> User chose: C) Add context
> User entered: "The ninja icon (hood-cloak) and switch toggle are the new
  additions. The middle splash screen guides users to turn OFF privacy mode."
```

The skill exports screenshots:

```
📸 Exporting 3 frames as PNG (2x scale)...
  ✅ 01-wallet-dropdown.png (149KB)
  ✅ 02-privacy-off.png (25KB)
  ✅ 03-privacy-on.png (6KB)
```

---

## Phase 2: Choose Confluence Location

```
Please select Confluence Space:

  A) CF — Cloud Futures
  B) ApolloX — ApolloX
  C) ⬆️ Go back

> User chose: A) CF
```

Browse directory tree:

```
📁 Location: CF (root)

  A) 📂 Simple Futures (ALP Model)
     ├ Overview
     ├ Architecture
     └ ...12 child pages total
  B) 📂 DEX
     ├ Apollox 链上衍生品
     ├ Apollox LP
     ├ DEX SPOT
     ├ Strategy Trading
     └ ...30 child pages total
  C) 📂 Astherus
     ├ L 1 Aster
     ├ Tokenomics
     └ ...5 child pages total
  D) ⬆️ Go back
  E) ✅ Place here (CF root)

> User chose: C) Astherus
```

```
📁 Location: CF / Astherus

  A) 📂 L 1 Aster
     ├ v1 L1 Explorer
     ├ L1 支持Solana
     ├ Aster L1（2025/11重启）
     ├ L1 V3
     └ ...10 child pages total
  B) 📄 Tokenomics (no children)
  C) ⬆️ Go back to CF root
  D) ✅ Place here (Astherus)

> User chose: A) L 1 Aster
```

```
📁 Location: CF / Astherus / L 1 Aster

  A) 📂 Aster L1（2025/11重启）
     ├ Aster Chain Staking
     ├ 测试网水龙头
     ├ Hidden Order ZK验证
     ├ RPC
     └ ...7 child pages total
  B) 📂 L1 V3
     ├ spot_api
     ├ perps_fapi
     ├ perps_bapi
     └ spot_bapi
  C) 📄 L1 用户模块 (no children)
  D) ⬆️ Go back to Astherus
  E) ✅ Place here (L 1 Aster)

> User chose: A) Aster L1（2025/11重启）
```

```
📁 Location: CF / Astherus / L 1 Aster / Aster L1（2025/11重启）

  A) 📄 Aster Chain Staking
  B) 📄 测试网水龙头
  C) 📄 Hidden Order ZK验证
  D) ⬆️ Go back to L 1 Aster
  E) ✅ Place here (Aster L1 2025/11重启)

> User chose: E) ✅ Place here
```

Confirm page title:

```
Page title:

  A) 隐私模式增加忍者icon（Recommended）
  B) Custom title (type in Other)
  C) ⬆️ Go back

> User chose: A) 隐私模式增加忍者icon
```

---

## Phase 3: Choose Jira Epic

```
Select Jira project:

  A) AP — ApolloX
  B) ⬆️ Go back

> User chose: A) AP
```

```
Select Epic to link:

  A) AP-1645 — Aster Chain L1
     └ 32 child issues, last updated: 2026-03-27
  B) AP-1200 — Explorer Improvements
     └ 18 child issues, last updated: 2026-03-20
  C) No Epic
  D) ⬆️ Go back

> User chose: A) AP-1645 — Aster Chain L1
```

```
About to create Jira Issue:
  Project: AP
  Type: Task
  Title: L1：隐私模式增加忍者icon及引导弹窗
  Parent: AP-1645 — Aster Chain L1

  A) ✅ Confirm
  B) Change title (type in Other)
  C) ⬆️ Go back

> User chose: A) ✅ Confirm
```

---

## Phase 4-7: Generate & Create

```
📝 Generating PRD...

  ✅ PRD generated (3 sections, 3 screenshots)

📄 Creating Confluence page...
  ✅ Page created: 隐私模式增加忍者icon
     https://company.atlassian.net/wiki/spaces/CF/pages/1193082973

📎 Uploading screenshots...
  ✅ 3 images uploaded

📄 Updating page with embedded images...
  ✅ Page updated (version 3)

🎫 Creating Jira issue...
  ✅ AP-10139 created

📝 Adding PRD to Jira comment...
  ✅ Comment added
```

---

## Final Summary

```
✅ All done!

📄 Confluence PRD: https://company.atlassian.net/wiki/spaces/CF/pages/1193082973
   Location: CF / Astherus / L 1 Aster / Aster L1（2025/11重启）/ 隐私模式增加忍者icon

🎫 Jira Issue: AP-10139 — L1：隐私模式增加忍者icon及引导弹窗
   Parent: AP-1645 — Aster Chain L1
   Link: https://company.atlassian.net/browse/AP-10139

📎 3 design screenshots uploaded to Confluence
📝 PRD added as Jira comment
```
