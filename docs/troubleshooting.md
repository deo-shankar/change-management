# Troubleshooting Guide

Common issues and solutions for Power BI change management with Git.

## Table of Contents
- [Git Issues](#git-issues)
- [VSCode Issues](#vscode-issues)
- [Power BI Issues](#power-bi-issues)
- [Authentication Issues](#authentication-issues)
- [Merge Conflicts](#merge-conflicts)
- [Power BI Service Issues](#power-bi-service-issues)
- [Deployment Pipeline Issues](#deployment-pipeline-issues)
- [Performance Issues](#performance-issues)

---

## Git Issues

### Issue: Git Command Not Found

**Symptoms:**
```
'git' is not recognized as an internal or external command
```

**Solutions:**

1. **Verify Git is installed:**
   ```bash
   git --version
   ```

2. **Reinstall Git:**
   - Windows: Download from https://git-scm.com/download/win
   - Mac: `brew install git`
   - Linux: `sudo apt install git`

3. **Check PATH environment variable:**
   - Windows: Add `C:\Program Files\Git\cmd` to PATH
   - Restart terminal/VSCode after changing PATH

4. **VSCode specific:**
   - Settings → Search "git path"
   - Set `git.path` to Git executable location

---

### Issue: Cannot Clone Repository

**Symptoms:**
```
fatal: repository 'https://...' not found
fatal: Authentication failed
```

**Solutions:**

1. **Verify repository URL:**
   - Azure DevOps: `https://dev.azure.com/org/project/_git/repo`
   - GitHub: `https://github.com/org/repo.git`

2. **Check repository access:**
   - Log into Azure DevOps/GitHub via browser
   - Verify you can see the repository
   - Request access from repository admin if needed

3. **Clear credentials and retry:**
   ```bash
   # Windows
   git credential-manager clear

   # Mac
   git credential-osxkeychain erase

   # Try clone again
   git clone <repo-url>
   ```

4. **Use Personal Access Token:**
   - Generate new PAT with appropriate permissions
   - Use PAT as password when prompted

---

### Issue: Permission Denied (SSH)

**Symptoms:**
```
Permission denied (publickey)
fatal: Could not read from remote repository
```

**Solutions:**

1. **Generate SSH key if you don't have one:**
   ```bash
   ssh-keygen -t ed25519 -C "your.email@company.com"
   ```

2. **Add SSH key to SSH agent:**
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

3. **Copy public key and add to Azure DevOps/GitHub:**
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
   - Azure DevOps: User Settings → SSH public keys
   - GitHub: Settings → SSH and GPG keys

4. **Test SSH connection:**
   ```bash
   # Azure DevOps
   ssh -T git@ssh.dev.azure.com

   # GitHub
   ssh -T git@github.com
   ```

---

### Issue: Uncommitted Changes Blocking Operations

**Symptoms:**
```
error: Your local changes to the following files would be overwritten
Please commit your changes or stash them before you merge
```

**Solutions:**

**Option 1: Commit the changes**
```bash
git add .
git commit -m "WIP: save current work"
```

**Option 2: Stash the changes**
```bash
# Save changes temporarily
git stash

# Do your operation (pull, checkout, etc.)

# Restore changes
git stash pop
```

**Option 3: Discard the changes**
```bash
# Discard all changes (CAUTION: Cannot be undone!)
git restore .
```

---

### Issue: Branch Diverged

**Symptoms:**
```
Your branch and 'origin/dev' have diverged,
and have 2 and 3 different commits each
```

**Solutions:**

**Option 1: Merge remote changes**
```bash
git pull origin dev
# Resolve any conflicts
```

**Option 2: Rebase onto remote**
```bash
git pull --rebase origin dev
# Resolve conflicts if any
git rebase --continue
```

**Option 3: Reset to remote (lose local commits!)**
```bash
# CAUTION: This discards your local commits
git fetch origin
git reset --hard origin/dev
```

---

## VSCode Issues

### Issue: Source Control Panel Empty

**Symptoms:**
- Source Control panel shows "No source control providers registered"
- Git commands not available

**Solutions:**

1. **Ensure you're in a Git repository:**
   - Open a folder that contains a `.git` subfolder
   - Or initialize: `git init`

2. **Reload VSCode:**
   - `Ctrl+Shift+P` → "Reload Window"

3. **Check Git path in VSCode:**
   - `Ctrl+,` → Search "git path"
   - Ensure it points to git executable

4. **Reinstall Git extension:**
   - Usually built-in, but can be disabled
   - Extensions → Search "Git" → Enable

---

### Issue: VSCode Shows Wrong Branch

**Symptoms:**
- Bottom-left corner shows wrong branch name
- Or shows "no branch"

**Solutions:**

1. **Refresh:**
   - Click branch name → Select correct branch

2. **Sync with repository:**
   ```bash
   git fetch origin
   ```

3. **Verify actual branch:**
   ```bash
   git branch --show-current
   ```

4. **Reload window:**
   - `Ctrl+Shift+P` → "Reload Window"

---

### Issue: Changes Not Appearing in Source Control

**Symptoms:**
- Made changes but Source Control panel shows "No changes"

**Solutions:**

1. **Check file is tracked:**
   ```bash
   git status
   ```

2. **Check .gitignore:**
   - File might be ignored
   - Review `.gitignore` file
   - Remove file from `.gitignore` if needed

3. **Refresh Source Control:**
   - Click refresh icon in Source Control panel

4. **Check file location:**
   - Ensure file is inside the repository folder

---

## Power BI Issues

### Issue: .pbip Format Not Available

**Symptoms:**
- "Power BI Project (.pbip)" option not in Save As dialog
- Only .pbix format available

**Solutions:**

1. **Update Power BI Desktop:**
   - Microsoft Store → Check for updates
   - Or download latest from https://powerbi.microsoft.com/desktop/

2. **Enable preview feature:**
   - File → Options and settings → Options
   - Preview features → ✅ "Power BI Project (.pbip) save option"
   - Restart Power BI Desktop

3. **Check version:**
   - Help → About
   - Ensure version is **October 2023 or later**

---

### Issue: Can't Open .pbip File

**Symptoms:**
- Double-clicking .pbip file doesn't open Power BI
- Error: "This file cannot be opened"

**Solutions:**

1. **Open via Power BI Desktop:**
   - Launch Power BI Desktop first
   - File → Open
   - Navigate to `.pbip` file (not the folder!)

2. **Check file extension:**
   - Must be `.pbip` (not `.pbip.Report`)
   - Don't try to open the folder

3. **Verify folder structure:**
   ```
   ReportName.Report/
   ├── definition/
   ├── .platform
   └── ReportName.pbip   ← Open this file
   ```

4. **Repair Power BI installation:**
   - Microsoft Store → Power BI Desktop → Advanced options → Repair

---

### Issue: .pbip File Corrupted After Git Operations

**Symptoms:**
- File won't open after pull/merge
- Error: "The file is corrupted and cannot be opened"

**Solutions:**

1. **Check for merge conflicts:**
   ```bash
   git status
   # Look for files with conflicts
   ```

2. **Discard local changes and re-pull:**
   ```bash
   git restore .
   git pull origin dev
   ```

3. **Revert to last working version:**
   ```bash
   # Find last working commit
   git log --oneline

   # Restore from specific commit
   git checkout abc1234 -- reports/ReportName.Report/
   ```

4. **Rebuild from .pbix:**
   - If you have a .pbix backup
   - Open .pbix → Save As → .pbip

---

### Issue: Large .pbip Files Slow Git Operations

**Symptoms:**
- Commits take very long
- Push/pull operations timeout
- Large repository size

**Solutions:**

1. **Remove embedded data (use DirectQuery or Import from source):**
   - Embedded data creates large files
   - Switch to DirectQuery where possible

2. **Use Git LFS for large files:**
   ```bash
   # Install Git LFS
   git lfs install

   # Track large file patterns
   git lfs track "*.pbip"

   # Commit .gitattributes
   git add .gitattributes
   git commit -m "Add Git LFS tracking"
   ```

3. **Clean up Git history:**
   ```bash
   # Remove large files from history (advanced - be careful!)
   git filter-branch --tree-filter 'rm -rf large-file.pbip' HEAD
   ```

4. **Optimize repository:**
   ```bash
   git gc --aggressive
   ```

---

## Authentication Issues

### Issue: Authentication Failed for Azure DevOps

**Symptoms:**
```
fatal: Authentication failed for 'https://dev.azure.com/...'
```

**Solutions:**

1. **Generate new Personal Access Token (PAT):**
   - Azure DevOps → User Settings → Personal Access Tokens
   - New Token → Select scopes: Code (Read, Write, Manage)
   - Copy token

2. **Use PAT as password:**
   - Username: (your email or leave blank)
   - Password: (paste PAT)

3. **Clear cached credentials:**
   ```bash
   git credential-manager clear
   ```

4. **Update remote URL to include username:**
   ```bash
   git remote set-url origin https://USERNAME@dev.azure.com/org/project/_git/repo
   ```

---

### Issue: GitHub Authentication Failed

**Symptoms:**
```
remote: Support for password authentication was removed
fatal: Authentication failed
```

**Solutions:**

1. **Generate Personal Access Token:**
   - GitHub → Settings → Developer settings → Personal access tokens
   - Generate new token (classic)
   - Select scopes: `repo` (all)

2. **Use token instead of password:**
   - Username: your GitHub username
   - Password: paste token

3. **Switch to SSH:**
   ```bash
   # Change remote to SSH
   git remote set-url origin git@github.com:org/repo.git
   ```

4. **Use GitHub CLI:**
   ```bash
   # Install GitHub CLI
   gh auth login
   ```

---

### Issue: Credential Manager Not Saving Password

**Symptoms:**
- Prompted for password on every push/pull
- Credentials not remembered

**Solutions:**

1. **Configure credential helper:**
   ```bash
   # Windows
   git config --global credential.helper manager

   # Mac
   git config --global credential.helper osxkeychain

   # Linux
   git config --global credential.helper store
   ```

2. **Verify credential helper:**
   ```bash
   git config --global credential.helper
   ```

3. **Manually store credentials (Linux):**
   ```bash
   # Creates ~/.git-credentials file (plaintext - not very secure)
   git config --global credential.helper store
   git pull  # Enter credentials once
   ```

---

## Merge Conflicts

### Issue: Merge Conflict in .pbip Files

**Symptoms:**
```
CONFLICT (content): Merge conflict in reports/Dashboard.Report/definition/report.json
Automatic merge failed; fix conflicts and then commit the result.
```

**Solutions:**

1. **View conflicted files:**
   ```bash
   git status
   # Look for "both modified" files
   ```

2. **Option A: Accept one version (simple approach):**
   ```bash
   # Keep your version
   git checkout --ours reports/Dashboard.Report/definition/report.json

   # Or keep their version
   git checkout --theirs reports/Dashboard.Report/definition/report.json

   # Mark as resolved
   git add reports/Dashboard.Report/definition/report.json
   git commit
   ```

3. **Option B: Manual merge (advanced):**
   - Open conflicted file in VSCode
   - Look for conflict markers:
     ```
     <<<<<<< HEAD
     Your changes
     =======
     Their changes
     >>>>>>> branch-name
     ```
   - Edit file to keep desired changes
   - Remove conflict markers
   - Save file
   ```bash
   git add <resolved-file>
   git commit
   ```

4. **Option C: Use Power BI to rebuild:**
   - Abort merge: `git merge --abort`
   - Open .pbip in Power BI Desktop
   - Manually apply the changes from both versions
   - Save
   - Commit

---

### Issue: Too Many Merge Conflicts

**Symptoms:**
- Dozens of conflicted files
- Overwhelming to resolve

**Solutions:**

1. **Abort merge and strategize:**
   ```bash
   git merge --abort
   ```

2. **Merge smaller chunks:**
   - Instead of merging entire branch
   - Merge individual commits using `git cherry-pick`

3. **Rebase instead of merge (cleaner):**
   ```bash
   git rebase dev
   # Resolve conflicts one commit at a time
   git rebase --continue
   ```

4. **Prevent conflicts:**
   - Pull frequently: `git pull origin dev`
   - Keep feature branches short-lived
   - Communicate with team about what files you're working on

---

## Power BI Service Issues

### Issue: Can't Connect Workspace to Git

**Symptoms:**
- "Git integration" tab not visible in workspace settings
- "Connect" button greyed out

**Solutions:**

1. **Check workspace capacity:**
   - Workspace must be in Premium capacity or Fabric
   - Workspace settings → Premium → Verify capacity

2. **Check permissions:**
   - Must have Admin or Member role on workspace
   - Contact workspace admin to grant access

3. **Check tenant settings:**
   - Admin might have disabled Git integration at tenant level
   - Contact Power BI admin

4. **Check licensing:**
   - Requires Power BI Premium or Fabric
   - Verify your organization has appropriate license

---

### Issue: Git Sync Failing

**Symptoms:**
- "Sync failed" error
- Changes not appearing in workspace after sync

**Solutions:**

1. **Check .pbip file validity:**
   - Try opening file in Power BI Desktop
   - Ensure file is not corrupted

2. **Check workspace capacity status:**
   - Capacity might be paused
   - Settings → Capacity → Verify status

3. **Check file size:**
   - Very large files (>1GB) may timeout
   - Reduce file size (remove embedded data, use DirectQuery)

4. **Retry sync:**
   - Wait a few minutes
   - Click "Sync" again

5. **Disconnect and reconnect Git:**
   - Workspace settings → Git integration → Disconnect
   - Wait 1 minute
   - Reconnect

---

### Issue: Changes Not Syncing from Git to Workspace

**Symptoms:**
- Pushed commits to Git
- But workspace doesn't show updates after sync

**Solutions:**

1. **Verify correct branch:**
   - Workspace settings → Git integration
   - Ensure connected to correct branch

2. **Check folder path:**
   - If workspace is connected to subfolder
   - Ensure commits are in that folder

3. **Manual sync:**
   - Source control → Update all
   - Sometimes auto-sync doesn't trigger

4. **Check commit is actually in Git:**
   - Open Azure DevOps/GitHub in browser
   - Navigate to repository
   - Verify commits are there

---

## Deployment Pipeline Issues

### Issue: Can't Create Deployment Pipeline

**Symptoms:**
- "Deployment pipelines" option not available
- Can't create new pipeline

**Solutions:**

1. **Check licensing:**
   - Requires Premium or Fabric
   - Verify organization has license

2. **Check permissions:**
   - Must have Admin role on all three workspaces (Dev, UAT, Prod)
   - Request access from workspace owners

3. **Check workspace capacity:**
   - All workspaces must be in Premium/Fabric capacity
   - Move workspaces to Premium capacity

---

### Issue: Deployment Fails

**Symptoms:**
- "Deployment failed" error
- Content not appearing in target workspace

**Solutions:**

1. **Check target workspace capacity:**
   - Ensure capacity is running (not paused)
   - Verify sufficient capacity resources

2. **Check data source credentials:**
   - Target workspace needs credentials configured
   - Settings → Data source credentials → Update

3. **Check deployment rules:**
   - Pipeline settings → Deployment rules
   - Ensure rules are configured correctly

4. **Deploy dataset first, then reports:**
   - If both changed, deploy in order
   - Dataset → Wait for completion → Then deploy reports

5. **Check error details:**
   - Click on failed deployment
   - Read error message for specific issue

---

### Issue: Deployment Rules Not Working

**Symptoms:**
- Deployed content still pointing to Dev data source
- Environment-specific parameters not applying

**Solutions:**

1. **Configure deployment rules:**
   - Pipeline → Stage → Settings
   - Add rules for:
     - Data source connections
     - Parameters
     - Variables

2. **Example deployment rule:**
   ```
   Type: Data source
   Source: dev-sql.company.com
   Target: prod-sql.company.com
   ```

3. **Verify rules are enabled:**
   - Rules must be created for each stage (UAT and Prod)

4. **Update credentials after deployment:**
   - Even with rules, credentials may need updating
   - Target workspace → Settings → Data source credentials

---

## Performance Issues

### Issue: Git Operations Very Slow

**Symptoms:**
- Commits take minutes
- Push/pull operations timeout

**Solutions:**

1. **Check repository size:**
   ```bash
   git count-objects -vH
   ```

2. **Remove large files from repository:**
   - Use `.gitignore` to exclude unnecessary files
   - Don't commit large data files

3. **Use shallow clone (faster initial clone):**
   ```bash
   git clone --depth 1 <repo-url>
   ```

4. **Optimize repository:**
   ```bash
   git gc --aggressive
   git prune
   ```

5. **Use Git LFS for large files:**
   ```bash
   git lfs install
   git lfs track "*.pbix"
   ```

---

### Issue: Power BI Desktop Slow with .pbip Files

**Symptoms:**
- Opening .pbip files takes a long time
- Saving is slow

**Solutions:**

1. **Remove embedded data:**
   - Use DirectQuery instead of Import mode
   - Or import from database, not from file

2. **Reduce model complexity:**
   - Remove unused tables, columns, measures
   - Simplify DAX calculations

3. **Close other reports:**
   - Power BI Desktop can only handle one .pbip at a time efficiently

4. **Increase system resources:**
   - Close other applications
   - Add more RAM if possible

---

## Getting Additional Help

If these solutions don't resolve your issue:

1. **Check Microsoft Documentation:**
   - [Power BI Git Integration Docs](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-git)
   - [Git Official Documentation](https://git-scm.com/doc)

2. **Contact Support:**
   - **Internal:** Your DevOps team or Git champion
   - **Microsoft:** Power BI support (if Premium licensed)

3. **Community Resources:**
   - Power BI Community Forums
   - Stack Overflow (tag: `powerbi` + `git`)

4. **Workshop Facilitator:**
   - Reach out to your workshop instructor

---

**Document Version:** 1.0
**Last Updated:** 2024

**Found a new issue?** Help improve this guide by documenting the solution!
