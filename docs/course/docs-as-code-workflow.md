---
title: Docs-as-Code Workflow Overview
description: High-level tool stages and detailed step-by-step workflow including Pull Request review and automated checks.
---

# Docs-as-Code Workflow Overview

Docs-as-Code applies the same tools and habits software engineers use for code to technical documentation. Every update starts in **Git version control**, moves through local authoring and peer review in a **Pull Request (PR)**, passes automated checks, and deploys automatically to the live site.

## High-Level Workflow (Tools by Stage)

At a high level, the workflow moves across four stages, starting with isolating work in Git before editing any files:

```mermaid
flowchart LR
    subgraph S1["1. Version Control"]
        direction TB
        T1["<b>Git</b><br/><small>Track history & isolate changes</small>"]
        T2["<b>GitHub Desktop</b><br/><small>Create branches, commit & push</small>"]
    end

    subgraph S2["2. Author"]
        direction TB
        T3["<b>Markdown</b><br/><small>Write structured content</small>"]
        T4["<b>VS Code</b><br/><small>Edit files & preview locally</small>"]
    end

    subgraph S3["3. Review & Test"]
        direction TB
        T5["<b>GitHub Pull Requests</b><br/><small>Peer review & approve edits</small>"]
        T6["<b>Vale</b><br/><small>Check style & grammar rules</small>"]
    end

    subgraph S4["4. Build & Publish"]
        direction TB
        T7["<b>Material for MkDocs</b><br/><small>Turn Markdown into HTML pages</small>"]
        T8["<b>GitHub Actions + Pages</b><br/><small>Automate builds & host live site</small>"]
    end

    S1 --> S2 --> S3 --> S4

    style S1 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#4a148c
    style S2 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style S3 fill:#fff8e1,stroke:#f57f17,stroke-width:2px,color:#e65100
    style S4 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
```

| Stage | Tool | Purpose |
| :--- | :--- | :--- |
| **1. Version Control** | Git | Tracks file history and isolates work on branches |
| **1. Version Control** | GitHub Desktop | Creates branches, commits snapshots, and pushes changes visually |
| **2. Author** | Markdown | Stores documentation as clean, structured plain text |
| **2. Author** | VS Code | Edits files with syntax highlighting and local live preview |
| **3. Review & Test** | GitHub Pull Requests | Collects peer review comments and formal approvals before merge |
| **3. Review & Test** | Vale | Flags style, terminology, and readability issues automatically |
| **4. Build & Publish** | Material for MkDocs | Builds searchable HTML pages from Markdown source files |
| **4. Build & Publish** | GitHub Actions & Pages | Runs automated builds and publishes the live website |

## Detailed Workflow (Including Pull Request Flow)

The second-level flow shows each step a writer follows from creating a branch through the Pull Request review loop and final deployment:

```mermaid
flowchart LR
    A["1. Branch<br/><small>GitHub Desktop</small>"] --> B["2. Write & Preview<br/><small>VS Code + Markdown</small>"]
    B --> C["3. Commit & Push<br/><small>Sync branch to GitHub</small>"]
    C --> D["4. Pull Request<br/><small>Open PR for peer review</small>"]
    D --> E{"5. Automated Checks<br/><small>Vale + MkDocs Build</small>"}
    E -- Pass & Approved --> F["6. Merge & Deploy<br/><small>Live Site (GitHub Actions)</small>"]
    E -- Fail or Requested Edits --> B

    style A fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#4a148c
    style B fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style C fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#4a148c
    style D fill:#fff8e1,stroke:#f57f17,stroke-width:2px,color:#e65100
    style E fill:#fff8e1,stroke:#f57f17,stroke-width:2px,color:#e65100
    style F fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
```

### Step-by-Step Breakdown

1. **Branch (GitHub Desktop):** Create a new branch from the main branch so unfinished edits never affect the live documentation.
2. **Write & Preview (VS Code + Markdown):** Draft or update Markdown files locally and inspect formatting, navigation, and diagrams before saving to Git.
3. **Commit & Push (GitHub Desktop):** Group related changes into a commit with a clear message and push the branch to GitHub.
4. **Pull Request (GitHub):** Open a Pull Request comparing your feature branch against the main branch, complete the self-review checklist, and request peer review.
5. **Automated Checks & Review Loop (Vale + MkDocs):** Automated workflows run style linting and test the site build while reviewers leave line-by-line feedback. If checks fail or reviewers request changes, update the files locally, commit, and push to the same branch to re-run checks automatically.
6. **Merge & Deploy (GitHub Actions + GitHub Pages):** Once checks pass and the PR is approved, merge it into the main branch to trigger an automatic build and publish the updated site.
