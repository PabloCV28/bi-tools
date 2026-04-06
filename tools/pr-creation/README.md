# PR creation

Standard helpers for **GitHub pull requests**: a GitHub Action for your repo, plus an optional editor command to draft a PR note before you push.

_In the **BI tools** repo this pack lives at **`tools/pr-creation/`**. Copy this folder (or only the workflow / command files) into another repository as described below._

---

## 1. GitHub Actions

1. Copy **`pr-creation.yml`** from `.github/workflows/` in this folder into **your GitHub repository**:

   `.github/workflows/pr-creation.yml`

2. Commit and push it to your default branch so Actions can run.

3. In GitHub: **Settings → Actions** (and **branch protection** if you use it) — allow workflows as you normally would for this repo.

The workflow runs when you **open or update a pull request** and when someone **pushes to `main` or `master`**. It saves a **markdown summary** (diff stats, file list, **review scope**) as a **workflow artifact** you can download from the **Actions** tab. On pull requests it also leaves a short **comment** with a link to that run and the same **file-count / small-PR** line.

Purpose and thresholds are **documented at the top of `pr-creation.yml`** (no dependency on an external PR or wiki). **Small PR** defaults to **≤ 3 files** in the diff; change `SMALL_PR_MAX_FILES` in both jobs in the YAML if your team agrees on another number. That label is informational only—not a merge gate.

The **`/create_pr_github`** slash command uses the **same rule** in **`commands/create_pr_github.md`** under **Definitions**—keep that section and `SMALL_PR_MAX_FILES` in sync if you change the threshold.

---

## 2. Slash command (`/create_pr_github`) — Cursor or Claude Code

1. Copy **`commands/create_pr_github.md`** into:

   - `.cursor/commands/create_pr_github.md` (Cursor), and/or  
   - `.claude/commands/create_pr_github.md` (Claude Code).

2. In chat, run **`/create_pr_github`**. It will confirm repo and branches, show what changed, ask you to approve, then write a local markdown draft you can use as your PR description. Default path in the command is `AGENT_KNOWLEDGE/docs/pull-requests/` — change that in the file if your project uses another folder.

---

## 3. How people usually work with `main`

- Use a **branch** for work, **open a pull request** when you are ready for review, and merge to **`main`** through that PR (your team can turn on required reviews in GitHub if you want).
- **Push your branch regularly** while you are working (for example at least once per day) so the PR stays up to date on GitHub.

---

## Files here

| Path | Use |
|------|-----|
| `.github/workflows/pr-creation.yml` | Install into your repo as above. |
| `commands/create_pr_github.md` | Optional; install into `.cursor/commands/` and/or `.claude/commands/`. |
| `README.md` | This file. |
