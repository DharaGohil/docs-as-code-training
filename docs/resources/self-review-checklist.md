---
title: Self-Review Checklist
description: Five-point editorial checklist for solo Pull Request reviews.
---

# Self-Review Checklist

Complete all five checks on your Pull Request's **Files changed** tab before merging:

1. **Frontmatter & headings:** Valid `---` YAML frontmatter at the top, one `#` H1 title, and sequential `##` / `###` subheadings.
2. **Actionable steps:** Every numbered step starts with a clear imperative verb and uses active voice.
3. **Formatting syntax:** Four-space indentation on `!!!` admonition blocks and matching closing fences on code and `mermaid` blocks.
4. **Navigation entry:** New page path is registered in `mkdocs.yml` relative to `docs/` using spaces (never tabs).
5. **Secrets check:** Zero real passwords, API tokens, or personal email addresses appear in the diff.
