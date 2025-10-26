# Environment Setup Guide

Complete guide for setting up your development environment for Power BI change management with Git.

## Table of Contents
1. [Prerequisites Checklist](#prerequisites-checklist)
2. [Install Git](#install-git)
3. [Install Visual Studio Code](#install-visual-studio-code)
4. [Install Power BI Desktop](#install-power-bi-desktop)
5. [Configure Git](#configure-git)
6. [Set Up Repository Access](#set-up-repository-access)
7. [Configure Power BI Service](#configure-power-bi-service)
8. [Verify Your Setup](#verify-your-setup)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites Checklist

Before you begin, ensure you have:

- [ ] Windows 10/11, macOS, or Linux computer
- [ ] Administrator rights (for software installation)
- [ ] Internet connection
- [ ] Organizational email account
- [ ] Access to Azure DevOps or GitHub (request from IT if needed)
- [ ] Access to Power BI Service (app.powerbi.com)
- [ ] Power BI Pro or Premium license

**Time Required:** 30-45 minutes

---

## Install Git

### Windows

**Option 1: Official Git for Windows**

1. Go to https://git-scm.com/download/win
2. Download the latest version (64-bit recommended)
3. Run the installer
4. Installation options (recommended settings):
   - ✅ Use Visual Studio Code as Git's default editor
   - ✅ Git from the command line and also from 3rd-party software
   - ✅ Use bundled OpenSSH
   - ✅ Use the OpenSSL library
   - ✅ Checkout Windows-style, commit Unix-style line endings
   - ✅ Use MinTTY
   - ✅ Default (fast-forward or merge)
   - ✅ Git Credential Manager
   - ✅ Enable file system caching
5. Click **Install**
6. Click **Finish**

**Option 2: Using Winget (Windows Package Manager)**
```powershell
winget install --id Git.Git -e --source winget
```

**Option 3: Using Chocolatey**
```powershell
choco install git
```

### macOS

**Option 1: Using Homebrew (Recommended)**
```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Git
brew install git
```

**Option 2: Xcode Command Line Tools**
```bash
xcode-select --install
```

**Option 3: Official Installer**
1. Go to https://git-scm.com/download/mac
2. Download the installer
3. Run and follow prompts

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install git
```

### Linux (Fedora/RHEL)
```bash
sudo dnf install git
```

### Verify Git Installation
```bash
# Check version
git --version

# Should output something like: git version 2.42.0
```

---

## Install Visual Studio Code

### Windows

1. Go to https://code.visualstudio.com/
2. Click **Download for Windows**
3. Run the installer (VSCodeUserSetup-{version}.exe)
4. Installation options:
   - ✅ Create a desktop icon
   - ✅ Add "Open with Code" action to Windows Explorer
   - ✅ Register Code as an editor for supported file types
   - ✅ Add to PATH
5. Click **Install**
6. Launch Visual Studio Code

### macOS

1. Go to https://code.visualstudio.com/
2. Click **Download for Mac**
3. Open the .zip file
4. Drag Visual Studio Code.app to Applications folder
5. Launch from Applications

### Linux (Debian/Ubuntu)
```bash
# Download and install
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code
```

### Install Recommended VSCode Extensions

Open VSCode and install these extensions:

1. **Git Graph** (mhutchie.git-graph)
   - Visual representation of Git branches
   - `Ctrl+Shift+X` → Search "Git Graph" → Install

2. **GitLens** (eamodio.gitlens)
   - Supercharges Git in VSCode
   - Search "GitLens" → Install

3. **Azure Repos** (ms-vsts.team) - If using Azure DevOps
   - Search "Azure Repos" → Install

---

## Install Power BI Desktop

### Method 1: Microsoft Store (Recommended)

1. Open **Microsoft Store** app
2. Search for **Power BI Desktop**
3. Click **Get** or **Install**
4. Launch Power BI Desktop
5. Sign in with your organizational account

**Advantages:**
- ✅ Automatic updates
- ✅ Easy installation
- ✅ No admin rights required (usually)

### Method 2: Direct Download

1. Go to https://powerbi.microsoft.com/desktop/
2. Click **Download free**
3. Choose language
4. Run **PBIDesktopSetup.exe** or **PBIDesktopSetup_x64.exe**
5. Follow installation wizard
6. Launch Power BI Desktop

### Verify Power BI Installation

1. Open Power BI Desktop
2. Click **File** → **Options and settings** → **Options**
3. Go to **Preview features**
4. Ensure **Power BI Project (.pbip) save option** is checked
5. Click **OK**
6. Restart Power BI Desktop if needed

**Check Version:**
- Click **Help** → **About**
- Ensure version is **October 2023 or later** (for .pbip support)
- If older, update via Microsoft Store or download latest version

---

## Configure Git

### Set Your Identity

Open terminal (Git Bash on Windows, Terminal on Mac/Linux):

```bash
# Set your name (will appear in commits)
git config --global user.name "John Doe"

# Set your email (use your work email)
git config --global user.email "john.doe@company.com"

# Verify
git config --global user.name
git config --global user.email
```

### Configure Default Editor

```bash
# Use VSCode as default editor
git config --global core.editor "code --wait"
```

### Configure Line Endings

**Windows:**
```bash
git config --global core.autocrlf true
```

**Mac/Linux:**
```bash
git config --global core.autocrlf input
```

### Configure Default Branch Name

```bash
# Use 'main' as default branch name (modern standard)
git config --global init.defaultBranch main
```

### Configure Credential Manager

**Windows:**
```bash
git config --global credential.helper manager
```

**Mac:**
```bash
git config --global credential.helper osxkeychain
```

**Linux:**
```bash
git config --global credential.helper store
```

### View All Configuration

```bash
git config --list
```

---

## Set Up Repository Access

### Azure DevOps

**Step 1: Verify Access**
1. Go to https://dev.azure.com/your-organization
2. Sign in with your organizational account
3. Verify you can see your project

**Step 2: Generate Personal Access Token (PAT)**
1. Click on your profile icon (top-right)
2. Click **Personal access tokens**
3. Click **+ New Token**
4. Settings:
   - **Name:** "Git Access for Power BI"
   - **Organization:** Your organization
   - **Expiration:** 90 days (or custom)
   - **Scopes:**
     - ✅ Code (Read, Write, & Manage)
     - ✅ Work Items (Read & Write) - optional
5. Click **Create**
6. **IMPORTANT:** Copy the token immediately (you won't see it again!)
7. Save it securely (password manager recommended)

**Step 3: Use PAT for Authentication**
When cloning/pulling/pushing:
- **Username:** (leave blank or use your email)
- **Password:** Paste your PAT

Git will remember it via credential manager.

### GitHub

**Step 1: Verify Access**
1. Go to https://github.com
2. Sign in
3. Navigate to your organization/repositories

**Step 2: Generate Personal Access Token**
1. Click your profile icon → **Settings**
2. Scroll down → **Developer settings**
3. Click **Personal access tokens** → **Tokens (classic)**
4. Click **Generate new token (classic)**
5. Settings:
   - **Note:** "Git Access for Power BI"
   - **Expiration:** 90 days
   - **Scopes:**
     - ✅ repo (all)
     - ✅ workflow (if using GitHub Actions)
6. Click **Generate token**
7. **Copy the token** immediately
8. Save securely

**Step 3: Use Token**
When Git prompts for password, use your PAT instead.

### SSH Key Setup (Alternative to PAT)

**Generate SSH Key:**
```bash
# Generate new SSH key
ssh-keygen -t ed25519 -C "your.email@company.com"

# Press Enter to accept default location
# Enter passphrase (optional but recommended)

# Start SSH agent
eval "$(ssh-agent -s)"

# Add key to agent
ssh-add ~/.ssh/id_ed25519
```

**Add to Azure DevOps:**
1. Copy public key: `cat ~/.ssh/id_ed25519.pub`
2. Go to Azure DevOps → User Settings → SSH public keys
3. Click **+ New Key**
4. Paste key, add name
5. Click **Add**

**Add to GitHub:**
1. Copy public key: `cat ~/.ssh/id_ed25519.pub`
2. GitHub → Settings → SSH and GPG keys
3. Click **New SSH key**
4. Paste key, add title
5. Click **Add SSH key**

---

## Configure Power BI Service

### Connect Workspace to Git (Admin Only)

**Prerequisites:**
- Admin or Member role on workspace
- Workspace must be in Premium capacity (or Fabric enabled)

**Steps:**
1. Go to https://app.powerbi.com
2. Navigate to your workspace
3. Click **Workspace settings** (gear icon)
4. Go to **Git integration** tab
5. Click **Connect**
6. Choose provider:
   - Azure DevOps
   - GitHub (Enterprise)
7. Select:
   - **Organization**
   - **Project**
   - **Repository**
   - **Branch** (e.g., `dev`)
   - **Folder** (optional, e.g., `/reports`)
8. Click **Connect**

**Verify:**
- You should see **Source control** button in workspace toolbar
- Status shows "Connected to Git"

---

## Verify Your Setup

Run this checklist to ensure everything is configured:

### 1. Git Verification
```bash
# Check Git version
git --version

# Check configuration
git config --global user.name
git config --global user.email

# Test credential helper
git config --global credential.helper
```

Expected output:
```
git version 2.42.0
Your Name
your.email@company.com
manager (Windows) or osxkeychain (Mac)
```

### 2. VSCode Verification
```bash
# Check VSCode installed
code --version
```

In VSCode:
- `Ctrl+Shift+G` opens Source Control panel
- `Ctrl+Shift+P` opens Command Palette
- Type "Git" - you should see many Git commands

### 3. Power BI Verification
1. Open Power BI Desktop
2. Create a simple report
3. Go to **File** → **Save As**
4. Verify **Power BI Project (*.pbip)** appears in file type dropdown
5. If yes, you're good to go!

### 4. Repository Access Verification
```bash
# Clone test repository
git clone https://dev.azure.com/your-org/your-project/_git/test-repo

# Or for GitHub
git clone https://github.com/your-org/test-repo.git
```

If clone succeeds, access is configured correctly!

### 5. End-to-End Test

Try this complete workflow:

```bash
# 1. Clone workshop repository
git clone <your-repo-url>
cd powerbi-workshop

# 2. Create test branch
git checkout -b test/setup-verification

# 3. Make a change
echo "Setup complete!" > setup-test.txt
git add setup-test.txt
git commit -m "[Test] Verify setup"

# 4. Push
git push -u origin test/setup-verification

# 5. Clean up
git checkout main
git branch -d test/setup-verification
git push origin --delete test/setup-verification
```

If all steps complete without errors, **you're all set!** ✅

---

## Troubleshooting

### Git Not Recognized
**Problem:** `'git' is not recognized as an internal or external command`

**Solution:**
1. Reinstall Git (ensure "Git from command line" option is checked)
2. Add Git to PATH manually:
   - Windows: Add `C:\Program Files\Git\cmd` to system PATH
   - Restart terminal/VSCode
3. Verify: `git --version`

### VSCode Can't Find Git
**Problem:** VSCode shows "Git not found"

**Solution:**
1. Open VSCode settings (`Ctrl+,`)
2. Search for "git path"
3. Set `git.path` to Git executable:
   - Windows: `C:\Program Files\Git\cmd\git.exe`
   - Mac: `/usr/local/bin/git`
4. Reload VSCode

### Power BI Can't Save as .pbip
**Problem:** .pbip option not available in Save As dialog

**Solution:**
1. Update Power BI Desktop to latest version
2. Enable preview feature:
   - File → Options → Preview Features
   - ✅ Check "Power BI Project (.pbip) save option"
   - Restart Power BI Desktop
3. If still not available, your version is too old - update via Microsoft Store

### Authentication Fails
**Problem:** "Authentication failed" when cloning/pushing

**Solution:**
**For Azure DevOps:**
1. Regenerate Personal Access Token (PAT)
2. Ensure PAT has `Code (Read, Write, & Manage)` scope
3. Use PAT as password (not your account password)
4. Clear cached credentials:
   ```bash
   git credential-manager clear
   ```

**For GitHub:**
1. Ensure you're using PAT, not password (password auth deprecated)
2. Regenerate token with `repo` scope
3. Clear cached credentials:
   ```bash
   # Windows
   cmdkey /delete:git:https://github.com

   # Mac
   git credential-osxkeychain erase
   ```

### Can't Connect Workspace to Git
**Problem:** "Git integration" tab not visible in workspace settings

**Solution:**
1. Verify workspace is in Premium capacity or Fabric
2. Ensure you have Admin or Member role
3. Check with IT: Git integration might be disabled at tenant level
4. Contact Power BI admin to enable

### Permission Denied (SSH)
**Problem:** `Permission denied (publickey)` when cloning via SSH

**Solution:**
1. Verify SSH key is added to SSH agent:
   ```bash
   ssh-add -l
   ```
2. Test SSH connection:
   ```bash
   # Azure DevOps
   ssh -T git@ssh.dev.azure.com

   # GitHub
   ssh -T git@github.com
   ```
3. If fails, re-add SSH key to Azure DevOps/GitHub

---

## Next Steps

Now that your environment is set up:

1. ✅ Review [git-cheatsheet.md](git-cheatsheet.md) for common commands
2. ✅ Start [Exercise 1](../exercises/exercise1.md) to clone the workshop repository
3. ✅ Join your organization's Git/DevOps training sessions
4. ✅ Bookmark this guide for future reference

---

## Additional Resources

- [Git Installation Guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [VSCode Git Integration](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Power BI .pbip Format Documentation](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview)
- [Azure DevOps Git Quickstart](https://learn.microsoft.com/en-us/azure/devops/repos/git/gitquickstart)

---

**Setup complete?** Great! You're ready for the workshop. 🎉

**Need help?** Contact your workshop facilitator or IT support team.
