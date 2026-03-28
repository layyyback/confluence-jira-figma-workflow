# Example: Full Workflow Walkthrough

This example shows the complete flow of turning a Figma design into a Confluence PRD + Jira Issue.

---

## Phase 0: MCP Environment Check

```
> /confluence-jira-figma-workflow

🔌 Checking MCP connections...

🔌 Environment Status:
  Jira/Confluence: ✅ Connected (mcp-atlassian)
  Figma: ✅ Connected (alice@acme.com)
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

Figma ✅ Verified (Alice Zhang)
```

---

## Phase 1: Select Figma Design

```
📐 Please provide a Figma design:

  A) Paste Figma URL
  B) Browse Figma projects
  C) Skip Figma

> User chose: A) Paste URL
> User entered: https://www.figma.com/design/Abc123.../App?node-id=1024-5678
```

The skill reads the Figma node tree and shows what it found:

```
📐 Found these design elements in the node:

  1. Header — Top navigation bar with search and profile
  2. Settings Panel — User preferences (Dark mode toggle)
     ├ Theme selector
     ├ Notification settings
     ├ Language picker
     ├ Save button
     └ Cancel button
  3. Settings Panel — User preferences (Light mode toggle)
     ├ Theme selector
     ├ Notification settings
     ├ Language picker
     ├ Save button
     └ Cancel button

  A) Include all — write all frames into PRD
  B) Let me choose — specify which frames to include
  C) Add context — provide product background (type in Other)
  D) ⬆️ Go back

> User chose: C) Add context
> User entered: "We're adding a dark mode toggle to the settings panel.
  The toggle should persist across sessions and sync with system preferences."
```

The skill exports screenshots:

```
📸 Exporting 3 frames as PNG (2x scale)...
  ✅ 01-header.png (85KB)
  ✅ 02-settings-dark.png (42KB)
  ✅ 03-settings-light.png (38KB)
```

---

## Phase 2: Choose Confluence Location

```
Please select Confluence Space:

  A) ENG — Engineering
  B) PROD — Product
  C) ⬆️ Go back

> User chose: B) PROD
```

Browse directory tree:

```
📁 Location: PROD (root)

  A) 📂 Web App
     ├ Homepage Redesign
     ├ Search Improvements
     ├ User Profile v2
     ├ Notification System
     └ ...15 child pages total
  B) 📂 Mobile App
     ├ iOS Release Notes
     ├ Android Release Notes
     ├ Push Notifications
     └ ...8 child pages total
  C) 📂 Platform
     ├ API Reference
     ├ Auth Service
     └ ...6 child pages total
  D) ⬆️ Go back
  E) ✅ Place here (PROD root)

> User chose: A) Web App
```

```
📁 Location: PROD / Web App

  A) 📂 Homepage Redesign
     ├ Hero Section
     ├ Feature Grid
     └ ...4 child pages total
  B) 📂 Search Improvements
     ├ Autocomplete
     ├ Filters
     └ Ranking Algorithm
  C) 📂 User Profile v2
     ├ Settings Page
     ├ Avatar Upload
     ├ Privacy Controls
     └ ...5 child pages total
  D) 📄 Notification System (no children)
  E) ⬆️ Go back to PROD root
  F) ✅ Place here (Web App)

> User chose: C) User Profile v2
```

```
📁 Location: PROD / Web App / User Profile v2

  A) 📄 Settings Page
  B) 📄 Avatar Upload
  C) 📄 Privacy Controls
  D) ⬆️ Go back to Web App
  E) ✅ Place here (User Profile v2)

> User chose: E) ✅ Place here
```

Confirm page title:

```
Page title:

  A) Dark Mode Toggle for Settings (Recommended)
  B) Custom title (type in Other)
  C) ⬆️ Go back

> User chose: A) Dark Mode Toggle for Settings
```

---

## Phase 3: Choose Jira Epic

```
Select Jira project:

  A) WEB — Web App
  B) MOB — Mobile App
  C) ⬆️ Go back

> User chose: A) WEB
```

```
Select Epic to link:

  A) WEB-450 — User Profile Revamp
     └ 24 child issues, last updated: 2026-03-27
  B) WEB-380 — Settings & Preferences
     └ 12 child issues, last updated: 2026-03-25
  C) No Epic
  D) ⬆️ Go back

> User chose: B) WEB-380 — Settings & Preferences
```

```
About to create Jira Issue:
  Project: WEB
  Type: Task
  Title: Add dark mode toggle to settings panel
  Parent: WEB-380 — Settings & Preferences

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
  ✅ Page created: Dark Mode Toggle for Settings
     https://acme.atlassian.net/wiki/spaces/PROD/pages/98765432

📎 Uploading screenshots...
  ✅ 3 images uploaded

📄 Updating page with embedded images...
  ✅ Page updated (version 3)

🎫 Creating Jira issue...
  ✅ WEB-512 created

📝 Adding PRD to Jira comment...
  ✅ Comment added
```

---

## Final Summary

```
✅ All done!

📄 Confluence PRD: https://acme.atlassian.net/wiki/spaces/PROD/pages/98765432
   Location: PROD / Web App / User Profile v2 / Dark Mode Toggle for Settings

🎫 Jira Issue: WEB-512 — Add dark mode toggle to settings panel
   Parent: WEB-380 — Settings & Preferences
   Link: https://acme.atlassian.net/browse/WEB-512

📎 3 design screenshots uploaded to Confluence
📝 PRD added as Jira comment
```
