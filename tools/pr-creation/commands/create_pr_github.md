# /create_pr_github — Prepare a GitHub pull request (documented + review)

**Install:** See **`README.md`** in this pack. Copy this file to `.cursor/commands/create_pr_github.md` and/or `.claude/commands/create_pr_github.md`, then run **`/create_pr_github`**. If your repo does not use `AGENT_KNOWLEDGE/`, create that path or edit this file (e.g. `docs/pull-requests/`).

## Purpose

**All expectations for this command live in this file.** Do not point reviewers at a specific PR number, ticket URL, or external doc as the “definition of done”—those go stale. If you need a checklist, write it here or in the PR body you generate.

Guide the user through a **GitHub pull request** with **no surprises**: confirm **repo**, **head**, and **base**; show **what will change**; wait for **explicit approval**; write a **markdown PR record** under `AGENT_KNOWLEDGE/docs/pull-requests/`. After push, **`.github/workflows/pr-creation.yml`** (if present) saves a summary artifact and comments on the PR; it uses **`SMALL_PR_MAX_FILES`** for the same **small-PR** threshold as below—**change both places together** if your team picks another number.

## Definitions (inline — edit here only)

- **Small PR (default):** **≤ 3** distinct paths changed vs the merge base. Count with `git diff --name-only <base>...<head>` on **committed** work vs `base`. This is a **review / communication hint**, not enforced by Git or this command.
- If you change the number, update **`SMALL_PR_MAX_FILES`** in **both** jobs inside **`pr-creation.yml`** so the Action and this command stay aligned.

## Parameters (from the user)

Ask if not already clear:

1. **Target GitHub repo** — `owner/repo` or the **remote name** (e.g. `origin`) you will push to. If only one remote exists, confirm it instead of guesswork.  
2. **Head branch** — branch that contains your work (default: current branch from `git branch --show-current`).  
3. **Base branch** — branch to merge **into** (default: ask once; typical values `main` or `master`; detect from `origin/HEAD` or the repo default if available).

## Steps

1. **Discover** — Run `git remote -v`, `git branch --show-current`, and `git status -sb`. Resolve **target repo** URL from the chosen remote.  
2. **Show the change list before approval** — Present a short, scannable summary:  
   - Uncommitted: `git diff --stat` and optionally `git diff --name-only`  
   - Committed vs base: `git fetch` the remote if needed (or use existing refs), then `git log --oneline <base>..<head>` and `git diff --stat <base>...<head>`  
   - **File count vs base (committed):** `git diff --name-only <base>...<head>` — count paths; state **N files** and whether **N ≤ 3** per **Definitions**. If the working tree is dirty, say so **separately** (uncommitted work is not part of that count unless the user wants it folded in—then say that explicitly).  
   Call out **unpushed commits** if any (`git log <remote>/<head>..<head>` when the branch tracks a remote).  
3. **Stop** — Ask: *“Approve creating the PR markdown file and proceed with the suggested git/push steps?”* Do **not** write the file or recommend destructive git until the user clearly approves.  
4. **Write the PR record** — On approval, create **one** file:

   `AGENT_KNOWLEDGE/docs/pull-requests/YYYYMMDD-<slug-from-branch>-pr.md`

   Use UTC date `YYYYMMDD` and a **slug** from the head branch (safe filename: lowercase, hyphens). If the folder does not exist, create it.

   **File template (fill every section):**

   - Title (suggested GitHub PR title)  
   - Target repo (`owner/repo`) + remote name  
   - Base ← Head branches  
   - **Scope:** files touched vs base (count); **small PR (≤3 files)?** yes/no — per **Definitions** in this command  
   - Summary (bullet list of **what** and **why**—no secrets)  
   - Changed areas (paths/modules)  
   - Testing / verification (what you ran or will run)  
   - Risk & rollout notes  
   - **Checklist:** commit remaining changes if any → push head branch → open PR on GitHub (UI or `gh pr create`) → confirm **PR creation** workflow ran (if `.github/workflows/pr-creation.yml` exists)

5. **Next actions** — Remind the user: commit the new markdown if desired, push the head branch to the agreed remote, open the PR; optional `gh pr create --title "..." --body-file path/to/file.md` if they use GitHub CLI.

## Checks

- Did the user confirm **repo**, **base**, and **head** before the file was written?  
- Does the summary match `git status` / `git diff` (no invented files)?  
- Did you report **file count** and **small vs larger** using **Definitions** above (not an external PR link)?  
- Is the file path under `AGENT_KNOWLEDGE/docs/pull-requests/` only (unless you edited the command for another folder)?

<!-- Optional: add a self-optimize skill in your project if you use this template; remove this block if unused. -->
