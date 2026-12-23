# Module 5: Local Preview & Live Deployment

**Estimated time:** 75 minutes
**Goal:** Preview your built Material for MkDocs site locally, merge your Pull Request into `main`, and publish it live with GitHub Pages.

## 1. Preview Locally in VS Code

1. Open VS Code's integrated terminal (**Terminal > New Terminal**).
2. Install Material for MkDocs (`9.*`) and start the local server:

```bash
pip install -r requirements.txt
mkdocs serve
```

3. Open `http://127.0.0` in your browser. Verify your new guide, warning admonition box, and Mermaid flowchart all render cleanly.
4. Press `Ctrl+C` in the terminal to stop the preview server.

## 2. Configure GitHub Pages

1. Open your fork on GitHub and go to **Settings > Pages**.
2. Under **Build and deployment > Source**, select **GitHub Actions**.

## 3. Merge Your Pull Request and Verify Live Site

1. Return to your open Pull Request on GitHub.
2. Confirm **Prose Lint** is green, then click **Merge pull request** > **Confirm merge**.
3. Open the **Actions** tab and watch **Deploy Docs** build and publish the site.
4. Visit `https://<your-username>.github.io/docs-as-code-starter/` to see your live documentation site.
5. In GitHub Desktop, switch **Current Branch** back to `main` and click **Pull origin** so your local copy matches the published branch.

> **Next step after this course:** Material for MkDocs (`9.*`) is in maintenance mode with no new features planned, which keeps this sandbox predictable. When you move on to a new production documentation site, check out Zensical, the project's successor.

## Module 5 Checkpoint

- `mkdocs serve` rendered your page, admonition box, and Mermaid diagram at `http://127.0.0.1:8000`.
- Your Pull Request is merged into `main`.
- **Deploy Docs** succeeded and your live GitHub Pages URL loads cleanly.
