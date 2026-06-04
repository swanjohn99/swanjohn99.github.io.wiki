# Cursor Git Single User Single Branch Guide

This is the exact command flow we used, in sequence, to set up a local repo and publish it with GitHub CLI.

------------------------------------------------------------
1) Start in your project folder
------------------------------------------------------------
cd c:\work\homeDepotExtension
ls

------------------------------------------------------------
2) Check git status and repo state
------------------------------------------------------------
git rev-parse --is-inside-work-tree
git status -sb

If NOT already a repo, run:
git init

------------------------------------------------------------
3) Force single-branch setup (main)
------------------------------------------------------------
git branch -M main
git status -sb

------------------------------------------------------------
11) Add files to .gitignore (so Git stops tracking temp/reference files)
------------------------------------------------------------
# Check if .gitignore exists in repo root
ls

# If .gitignore does not exist, create it
New-Item -Path ".gitignore" -ItemType File

# Add ignore rules (examples)
Add-Content .gitignore ".clasp.json"
Add-Content .gitignore "*.log"
Add-Content .gitignore ".env"

------------------------------------------------------------
4) Initial commit
------------------------------------------------------------
git add .
git status -sb
git commit -m "Initial commit"
git status -sb

------------------------------------------------------------
5) Confirm no remote exists yet (optional check)
------------------------------------------------------------
git remote -v

------------------------------------------------------------
6) Install and verify GitHub CLI (gh)
------------------------------------------------------------
winget --version
winget install --id GitHub.cli -e --source winget --accept-package-agreements --accept-source-agreements

Login:
gh auth login

Verify:
gh auth status

------------------------------------------------------------
7) IMPORTANT: If Cursor terminal says "gh is not recognized"
------------------------------------------------------------
Action:
- Restart Cursor completely (close and reopen app), OR open a brand new terminal session after install/login.

Then verify again:
gh --version
gh auth status

------------------------------------------------------------
8) Create GitHub repo and push in one step
------------------------------------------------------------
gh repo create homeDepotExtension --private --source . --remote origin --push

Optional: open repo page
gh repo view --web

------------------------------------------------------------
9) Alternative push method (if not using gh create)
------------------------------------------------------------
git remote add origin https://github.com/swanjohn99/homeDepotExtension.git
git push -u origin main

10) Add OR update files later and push to GitHub (manual workflow)
------------------------------------------------------------
After you add new files or change existing ones in the project folder, run these in order:

# 1) See what changed
#   ?? = new untracked file
#   M  = modified existing file
git status --short

# 2) Optional: preview the actual content changes
git diff          # shows changes for modified files (M)
git diff --staged # shows what is already staged (after git add)

# 3) Stage the new/changed file(s)
# Option A: stage one specific file (new OR modified)
git add "hd-export-extension/background.js"
git add "hd-export-extension/manifest.json"

# Option B: stage everything new/changed at once
git add .

# 4) Confirm what is staged
git status --short

# 5) Commit with a clear message
# Example for NEW file:
git commit -m "Add Chrome extension best practices guide"

# Example for UPDATED files:
git commit -m "Add CSV/DOM/PDF extractors and update background logic"

# 6) Push to GitHub (main already tracks origin/main after first push)
git push

# 7) Verify clean state
git status -sb

Expected result after push:
- Commit appears on GitHub repo main branch
- git status shows: ## main...origin/main (no ?? or M lines)

Examples we used:
- New file: CHROME_EXTENSION_BEST_PRACTICES.md
- Commit: e5db728 - "Add Chrome extension best practices guide"
- New + updated files: hd-export-extension/background.js, manifest.json, popup.js,
  csvExtractor.js, domExtractor.js, extractorIndex.js, pdfProcessor.js
- Commit: 7c6c892 - "Add CSV/DOM/PDF extractors and update background logic"
- Push: git push (from main to origin/main)



# Check status
git status --short

# Important: if file was already tracked, remove it from git index (keeps local file)
git rm --cached "DOM Structure.txt"

# Stage and commit only .gitignore update (and untrack change if used)
git add .gitignore
git add -u
git commit -m "Update gitignore rules"
git push

# Verify ignored file no longer appears in git status as untracked
git status -sb

