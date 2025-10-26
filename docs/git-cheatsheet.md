# Git Cheat Sheet for Power BI Development

Quick reference guide for common Git commands used in Power BI change management workflows.

## Table of Contents
- [Setup & Configuration](#setup--configuration)
- [Repository Operations](#repository-operations)
- [Branch Management](#branch-management)
- [Making Changes](#making-changes)
- [Viewing History](#viewing-history)
- [Collaboration](#collaboration)
- [Troubleshooting](#troubleshooting)

---

## Setup & Configuration

### Initial Git Configuration
```bash
# Set your name (appears in commits)
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@company.com"

# Check configuration
git config --list

# Set default editor (optional)
git config --global core.editor "code --wait"  # VSCode
```

### Verify Installation
```bash
# Check Git version
git --version

# View help for any command
git help <command>
git help commit
```

---

## Repository Operations

### Clone a Repository
```bash
# Clone from Azure DevOps
git clone https://dev.azure.com/org/project/_git/repo-name

# Clone from GitHub
git clone https://github.com/org/repo-name.git

# Clone to specific folder
git clone https://github.com/org/repo-name.git my-folder
```

### Initialize a New Repository
```bash
# Create new Git repository in current folder
git init

# Add remote repository
git remote add origin https://github.com/org/repo-name.git

# Verify remote
git remote -v
```

### Check Repository Status
```bash
# See current status
git status

# Short status
git status -s
```

---

## Branch Management

### View Branches
```bash
# List local branches
git branch

# List all branches (local + remote)
git branch -a

# List remote branches only
git branch -r

# View current branch
git branch --show-current
```

### Create Branches
```bash
# Create new branch
git branch feature/new-feature

# Create and switch to new branch
git checkout -b feature/new-feature

# Create branch from specific commit
git checkout -b feature/new-feature abc1234
```

### Switch Branches
```bash
# Switch to existing branch
git checkout dev

# Switch to main/master
git checkout main

# Switch to previous branch
git checkout -
```

### Delete Branches
```bash
# Delete local branch (safe - prevents deleting unmerged)
git branch -d feature/old-feature

# Force delete local branch
git branch -D feature/old-feature

# Delete remote branch
git push origin --delete feature/old-feature
```

### Rename Branch
```bash
# Rename current branch
git branch -m new-branch-name

# Rename different branch
git branch -m old-name new-name
```

---

## Making Changes

### Stage Changes
```bash
# Stage specific file
git add reports/SalesDashboard.pbip

# Stage all changes
git add .

# Stage all .json files
git add *.json

# Stage changes interactively
git add -p
```

### Unstage Changes
```bash
# Unstage specific file
git restore --staged filename

# Unstage all files
git restore --staged .
```

### Commit Changes
```bash
# Commit with message
git commit -m "[Feature] Add sales dashboard"

# Commit with detailed message
git commit -m "[Feature] Add sales dashboard" -m "Added regional breakdown visual and KPI card"

# Commit and stage all tracked files
git commit -am "Update dashboard layout"

# Amend last commit (add forgotten changes)
git add forgotten-file.json
git commit --amend --no-edit
```

### Discard Changes
```bash
# Discard changes in specific file
git restore filename

# Discard all changes in working directory
git restore .

# Discard all changes including untracked files
git clean -fd
```

### Stash Changes
```bash
# Save current changes temporarily
git stash

# Stash with description
git stash save "WIP: working on regional chart"

# List all stashes
git stash list

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{1}

# Delete stash
git stash drop stash@{0}
```

---

## Viewing History

### View Commit Log
```bash
# View commit history
git log

# View concise log
git log --oneline

# View last 5 commits
git log -5

# View log with graph
git log --graph --oneline --all

# View commits by author
git log --author="Your Name"

# View commits in date range
git log --since="2024-01-01" --until="2024-12-31"
```

### View Changes
```bash
# View changes in working directory
git diff

# View staged changes
git diff --staged

# View changes in specific file
git diff filename

# View changes between branches
git diff dev main

# View changes between commits
git diff abc1234 def5678
```

### View File History
```bash
# View commits that changed a file
git log -- filename

# View detailed changes to file
git log -p -- filename

# Show who changed each line (blame)
git blame filename
```

---

## Collaboration

### Fetch & Pull
```bash
# Fetch changes from remote (doesn't merge)
git fetch origin

# Pull changes from remote (fetch + merge)
git pull

# Pull from specific branch
git pull origin dev

# Pull with rebase instead of merge
git pull --rebase origin dev
```

### Push Changes
```bash
# Push current branch
git push

# Push to specific remote and branch
git push origin feature/my-feature

# Push and set upstream tracking
git push -u origin feature/my-feature

# Force push (use with caution!)
git push --force-with-lease
```

### Sync with Remote
```bash
# Full sync workflow
git fetch origin          # Get latest from remote
git checkout dev          # Switch to dev
git pull origin dev       # Pull latest dev
git checkout feature/xyz  # Back to your branch
git merge dev             # Merge dev into your branch
```

---

## Merge & Rebase

### Merge Branches
```bash
# Merge feature branch into current branch
git merge feature/my-feature

# Merge with no fast-forward (creates merge commit)
git merge --no-ff feature/my-feature

# Abort merge if conflicts
git merge --abort
```

### Rebase
```bash
# Rebase current branch onto dev
git rebase dev

# Continue rebase after resolving conflicts
git rebase --continue

# Skip current commit during rebase
git rebase --skip

# Abort rebase
git rebase --abort
```

### Resolve Conflicts
```bash
# View files with conflicts
git status

# After manually editing files to resolve conflicts:
git add resolved-file.json
git commit  # Complete the merge
```

---

## Troubleshooting

### Undo Commits
```bash
# Undo last commit, keep changes
git reset --soft HEAD~1

# Undo last commit, discard changes
git reset --hard HEAD~1

# Undo last 3 commits
git reset --hard HEAD~3

# Revert a commit (creates new commit)
git revert abc1234
```

### View Remote Information
```bash
# View remote URLs
git remote -v

# View remote branches
git remote show origin

# Change remote URL
git remote set-url origin https://new-url.git
```

### Clean Up
```bash
# Remove untracked files
git clean -n  # Dry run (preview)
git clean -f  # Actually remove

# Remove ignored files too
git clean -fdX

# Prune deleted remote branches
git remote prune origin
```

### Find Lost Commits
```bash
# View reference log (all operations)
git reflog

# Restore lost commit
git checkout abc1234
git checkout -b recovered-branch
```

---

## Power BI Specific Workflows

### Baseline a New Report
```bash
git add reports/NewDashboard.Report/
git commit -m "[Baseline] Initial baseline of New Dashboard"
git push origin dev
```

### Feature Development Workflow
```bash
# 1. Start from dev
git checkout dev
git pull origin dev

# 2. Create feature branch
git checkout -b feature/add-kpi-visual

# 3. Make changes in Power BI, save as .pbip

# 4. Stage and commit
git add .
git commit -m "[Feature] Add monthly KPI visual"

# 5. Push feature branch
git push -u origin feature/add-kpi-visual

# 6. Create Pull Request in Azure DevOps/GitHub
```

### After PR is Merged
```bash
# 1. Switch back to dev
git checkout dev

# 2. Pull merged changes
git pull origin dev

# 3. Delete local feature branch
git branch -d feature/add-kpi-visual

# 4. Verify
git log --oneline -5
```

---

## Quick Reference Table

| Task | Command |
|------|---------|
| Clone repository | `git clone <url>` |
| Check status | `git status` |
| Create branch | `git checkout -b <name>` |
| Switch branch | `git checkout <name>` |
| Stage all changes | `git add .` |
| Commit | `git commit -m "message"` |
| Push | `git push` |
| Pull | `git pull` |
| View log | `git log --oneline` |
| View changes | `git diff` |
| Merge branch | `git merge <branch>` |
| Undo last commit | `git reset --soft HEAD~1` |

---

## Common Scenarios

### "I made changes on the wrong branch"
```bash
# Save your changes
git stash

# Switch to correct branch
git checkout correct-branch

# Apply your changes
git stash pop
```

### "I need to update my feature branch with latest dev"
```bash
git checkout dev
git pull origin dev
git checkout feature/my-feature
git merge dev
# Or: git rebase dev
```

### "I want to see what changed in a PR"
```bash
# Fetch the PR branch
git fetch origin pull/123/head:pr-123

# Check it out
git checkout pr-123

# View changes
git diff dev
```

### "I accidentally committed to dev instead of feature branch"
```bash
# On dev branch with your commit
git reset --soft HEAD~1

# Create and switch to feature branch
git checkout -b feature/my-feature

# Commit again
git commit -m "Your message"
```

---

## Best Practices

✅ **Do:**
- Commit often with clear messages
- Pull before starting work each day
- Use feature branches for all changes
- Keep commits small and focused
- Write descriptive commit messages

❌ **Don't:**
- Commit directly to main/prod
- Force push to shared branches
- Commit large binary files (use Git LFS if needed)
- Use vague commit messages ("updates", "changes")
- Work for days without pushing

---

## Additional Resources

- [Official Git Documentation](https://git-scm.com/doc)
- [Pro Git Book (Free)](https://git-scm.com/book/en/v2)
- [GitHub Git Cheat Sheet (PDF)](https://education.github.com/git-cheat-sheet-education.pdf)
- [Visual Git Guide](https://marklodato.github.io/visual-git-guide/index-en.html)

---

**Print this page for quick reference at your desk!**

**Questions?** Contact your Git champion or DevOps team.
