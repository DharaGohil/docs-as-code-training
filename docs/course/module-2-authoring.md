# Module 2: Authoring in Plain Text

**Estimated time:** 60 minutes
**Goal:** Copy the starter template, write a structured how-to guide in Markdown with YAML frontmatter, an admonition callout, and a Mermaid diagram, and inspect your rendered draft side by side in VS Code.

## 1. Confirm Your Branch and Copy the Template

1. Check the bottom-left status bar in VS Code (or **Current Branch** in GitHub Desktop) and confirm it reads `docs/add-quickstart`.
2. In VS Code's **Explorer** sidebar, expand `docs` > `guides`.
3. Right-click `quickstart-template.md` and select **Copy**.
4. Right-click the `guides` folder and select **Paste**.
5. Rename the copied file to `first-api-key.md`.

## 2. Turn On Side-by-Side Markdown Preview

1. Double-click `docs/guides/first-api-key.md` to open it.
2. Press `Ctrl+K`, then `V` on Windows/Linux (`Cmd+K`, then `V` on macOS)—or click **Open Preview to the Side** in the top-right tab bar.

> **[Screenshot cue 1 — VS Code split editor & preview]:** Capture `docs/guides/first-api-key.md` on the left pane and the rendered preview on the right pane, highlighting **Open Preview to the Side**.

## 3. Add YAML Frontmatter and Headings

Replace the contents of `docs/guides/first-api-key.md` with:

```markdown
---
title: Create Your First API Key
description: Generate a scoped API key and verify it with a test request.
---

# Create Your First API Key

Use an API key to authenticate requests from your local app to the sandbox service.

## Prerequisites

- An active sandbox account
- Permission to manage workspace tokens
```

> **[Screenshot cue 2 — Frontmatter & heading hierarchy]:** Show the top lines in the left editor pane with a callout around the `---` YAML block and an arrow pointing to the rendered title on the right pane.

## 4. Add Steps, a Code Block, and an Admonition

Add this section below `## Prerequisites` (indent admonition body lines by four spaces):

````markdown
## Steps

1. Open **Settings** > **API Keys** in the sandbox dashboard.
2. Select **New Key**, enter `local-dev`, and choose **Read-only**.
3. Copy the generated value right away.

!!! warning "Store your key safely"
    The dashboard shows the full key only once. Save it in a password manager or `.env` file instead of committing it to Git.

## Verify the Key

Send a quick test request from your terminal:

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" https://example.com
```
````

## 5. Add a Mermaid Diagram in Plain Text

Add a flowchart at the bottom of `docs/guides/first-api-key.md`:

````markdown
## Request Flow

```mermaid
flowchart LR
    A[Local App] -->|Authorization header| B[API Gateway]
    B --> C{Key Valid?}
    C -->|Yes| D[200 OK]
    C -->|No| E[401 Unauthorized]
```
````

Save the file (`Ctrl+S` / `Cmd+S`). If raw Mermaid text appears in preview, install **Markdown Preview Mermaid Support** from VS Code's **Extensions** sidebar.

> **[Screenshot cue 3 — Rendered Mermaid flowchart in VS Code preview]:** Capture the `mermaid` fenced block in the left pane alongside the rendered left-to-right flowchart in the right pane.

## 6. Register the Page in `mkdocs.yml`

Open `mkdocs.yml` and add `first-api-key.md` under `nav:` > `Guides:` using spaces for indentation:

```yaml
  - Guides:
      - Quickstart Template: guides/quickstart-template.md
      - Create Your First API Key: guides/first-api-key.md
```

Save `mkdocs.yml`.

## Module 2 Checkpoint

- `docs/guides/first-api-key.md` exists on `docs/add-quickstart` and is saved.
- The file starts with valid `---` YAML frontmatter and has one `#` H1 heading.
- Admonition lines use four-space indentation and the `mermaid` block closes with three backticks.
- `mkdocs.yml` lists `guides/first-api-key.md` under `Guides:`.

