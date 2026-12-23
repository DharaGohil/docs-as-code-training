# Module 1: Foundations & Environment Setup

**Estimated time:** 45 minutes
**Goal:** Install your tools, copy the starter project to your own GitHub account, download it to your computer, and create your first safe working branch—without touching the command line.

## 1. Why Docs-as-Code Works for Writers

In a traditional setup, you draft in Google Docs or Word, email a link to an engineer, paste comments back and forth, and manually copy the final text into a CMS. Docs stay out of sync with product releases because they live in a separate place.

With Docs-as-Code, documentation follows the same workflow as software:

- **Plain text files:** You write in Markdown (`.md`) inside a code editor instead of a word processor.
- **Version history:** Git records every edit, who made it, and why—no more `UserGuide_v4_FINAL_edit2.docx`.
- **Safe drafts via branches:** A **branch** is a private copy of the project where you can edit freely without changing the live site.
- **Automated checks:** Tools check style and formatting whenever you submit a draft for review.

## 2. Install Your Tools

1. Create a free account on [GitHub](https://github.com) if you don't already have one.
2. Download and install [Visual Studio Code](https://visualstudio.com) (VS Code).
3. Download and install [GitHub Desktop](https://github.com).
4. Open **GitHub Desktop**, select **Sign in to GitHub.com**, and finish signing in through your browser.
5. Confirm your **Name** and **Email** on the **Configure Git** screen, then click **Finish**.

> **[Screenshot cue 1 — GitHub Desktop Sign-In & Configure Git]:** Capture the **Configure Git** modal with the **Name** and **Email** fields filled in and a callout box around the **Finish** button. Blur any personal email address.

## 3. Fork the Starter Repository

1. Open the [`docs-as-code-starter`](https://github.com/DharaGohil/docs-as-code-starter.git) repository page in your browser while signed in to GitHub.
2. Click **Fork** in the top-right corner of the page.
3. Leave the default repository name (`docs-as-code-starter`) and click **Create fork**.
4. Wait until your browser loads `https://github.com<your-username>/docs-as-code-starter`.

## 4. Clone Your Fork to Your Computer

1. Switch to **GitHub Desktop**.
2. Go to **File > Clone Repository**.
3. Select the **GitHub.com** tab and click `<your-username>/docs-as-code-starter` in the list.
4. Check **Local Path** and click **Clone**.

> **[Screenshot cue 2 — Clone a Repository dialog]:** Show the **GitHub.com** tab active, `<your-username>/docs-as-code-starter` highlighted, an arrow pointing to **Local Path**, and a callout around **Clone**.

5. Click **Open in Visual Studio Code** on the main screen to confirm `docs/`, `mkdocs.yml`, and `requirements.txt` appear in the left sidebar.

> **[Screenshot cue 3 — GitHub Desktop main workspace]:** Capture the empty-changes landing view with **Current Repository** set to `docs-as-code-starter`, **Current Branch** set to `main`, and a highlight box around **Open in Visual Studio Code**.

## 5. Create Your First Working Branch

1. Return to **GitHub Desktop**.
2. Click **Current Branch** in the top toolbar (currently `main`).
3. Click **New Branch**.
4. Type `docs/add-quickstart` in the **Name** box.
5. Confirm it is based on `main`, then click **Create Branch**.

> **[Screenshot cue 4 — Create a Branch modal]:** Capture the open **Create a Branch** dialog showing `docs/add-quickstart` in **Name**, `main` as the base branch, and a highlight around **Create Branch**.

## Module 1 Checkpoint

- **Current Repository** in GitHub Desktop reads `docs-as-code-starter`.
- **Current Branch** in GitHub Desktop reads `docs/add-quickstart`.
- The folder opens cleanly inside VS Code.
- `docs/guides/quickstart-template.md` is visible in VS Code's file explorer.
