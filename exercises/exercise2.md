# Exercise 2: Create Feature Branch & Make Changes

**Duration:** 5 minutes
**Difficulty:** Beginner

## Objective

Learn how to create a feature branch, make changes to your Power BI report, and commit those changes using Git branching workflow.

## What You'll Learn

- Creating and switching between Git branches
- Making changes to .pbip files
- Reviewing diffs (what changed) in VSCode
- Committing changes to a feature branch
- Pushing feature branches to remote

## Prerequisites

- [x] Completed Exercise 1 (baseline report exists)
- [x] VSCode open with powerbi-workshop repository
- [x] Power BI Desktop installed

## Why Feature Branches?

**Feature branches** allow you to:
- Work on changes **independently** from the main codebase
- Experiment safely without affecting others
- Enable **parallel development** (multiple people, multiple features)
- Provide clear **isolation** for each change/feature
- Make it easy to **abandon** work if needed (just delete the branch)

## Branching Strategy

```
main (production)
  ↑
dev (development)
  ↑
feature/your-feature ← You'll work here
```

## Step-by-Step Instructions

### Step 1: Verify Current Branch

1. Open VSCode with the powerbi-workshop repository
2. Look at the **bottom-left corner** of VSCode
3. You should see the current branch name (likely `main` or `dev`)
4. This indicator shows which branch you're currently on

### Step 2: Create a New Feature Branch

**Option A: Using VSCode UI**

1. Click on the branch name in the bottom-left corner
2. A menu will appear - select **"Create new branch..."**
3. Enter the branch name:
   ```
   feature/add-regional-breakdown
   ```
4. Press `Enter`
5. VSCode automatically switches to your new branch

**Option B: Using Terminal**

1. Open terminal in VSCode (`Ctrl+``)
2. Run:
   ```bash
   git checkout -b feature/add-regional-breakdown
   ```
3. You'll see: "Switched to a new branch 'feature/add-regional-breakdown'"

### Step 3: Verify You're on the Feature Branch

Check the bottom-left corner - it should now say `feature/add-regional-breakdown`

### Step 4: Open Power BI Report

1. Open Power BI Desktop
2. Click **File → Open**
3. Navigate to your repository:
   ```
   ~/Documents/powerbi-workshop/reports/SalesDashboard.Report/
   ```
4. Open `SalesDashboard.pbip`

### Step 5: Make Changes to the Report

Add a new visual showing sales breakdown by region:

**Option 1: Add a Pie Chart**
1. Click on empty space on the canvas
2. Select **Pie Chart** from Visualizations
3. Drag fields:
   - **Legend:** Region
   - **Values:** Sales
4. Position it nicely on the canvas
5. Add title: "Sales by Region"

**Option 2: Add a New Measure**
1. In the Data pane, right-click on **SalesData** table
2. Select **New measure**
3. Enter this DAX formula:
   ```DAX
   Average Sales = AVERAGE(SalesData[Sales])
   ```
4. Press `Enter`

**Option 3: Add a Slicer**
1. Click on empty space
2. Select **Slicer** from Visualizations
3. Drag **Region** to the Field well
4. Now users can filter by region!

**Choose at least ONE of the above changes** (or make your own change!)

### Step 6: Save the Changes

1. Press `Ctrl+S` or click **File → Save**
2. Close Power BI Desktop (or keep it open)

### Step 7: Review Changes in VSCode

1. Switch back to VSCode
2. Open the **Source Control** panel (`Ctrl+Shift+G`)
3. You'll see modified files under "Changes"
4. Look for files like:
   - `definition/pages/page.json`
   - `definition/report.json`

**Click on a modified file** to see the diff view:
- **Red lines (-):** What was removed
- **Green lines (+):** What was added
- You can see the exact changes in JSON format!

### Step 8: Review Your Changes

Before committing, ask yourself:
- ✅ Did I make the changes I intended?
- ✅ Do the changes make sense?
- ✅ Are there any unintended modifications?

If you see changes you didn't intend:
- Right-click the file → **Discard Changes** to revert

### Step 9: Stage the Changes

1. In Source Control panel, hover over "Changes"
2. Click the **+** button to stage all changes
3. Files move to "Staged Changes" section

**Why Stage?** Staging lets you choose exactly which changes to include in this commit (you might not want to commit everything).

### Step 10: Write Commit Message

In the message box, write a descriptive commit message:

```
[Feature] Add regional sales breakdown visual

Added a pie chart showing sales distribution across regions.
This helps identify which regions are contributing most to revenue.
```

**Or if you added a measure:**

```
[Feature] Add Average Sales measure

Created new DAX measure to calculate average sales.
This enables comparison against individual sale amounts.
```

**Or if you added a slicer:**

```
[Feature] Add region filter slicer

Added slicer for filtering dashboard by region.
Improves interactivity and allows focused analysis.
```

### Step 11: Commit the Changes

1. Click the **✓ Commit** button
2. Your changes are now committed to the **feature branch**
3. The Source Control panel should show "No changes"

### Step 12: Push Feature Branch to Remote

This is important - it backs up your work and makes it available for Pull Requests!

**Option A: Using VSCode UI**
1. Click the **⋯** menu in Source Control
2. Select **Push**
3. If this is the first push, you'll see a prompt to publish the branch
4. Click **Publish Branch**

**Option B: Using Terminal**
```bash
git push -u origin feature/add-regional-breakdown
```

The `-u` flag sets up tracking so future pushes are easier.

### Step 13: Verify on Remote

1. Open your browser
2. Go to Azure DevOps or GitHub
3. Navigate to **Branches** section
4. You should see your new branch: `feature/add-regional-breakdown`
5. Click on it to see your commit

## Success Criteria

By the end of this exercise, you should have:

- [x] Created a feature branch locally
- [x] Made changes to the Power BI report
- [x] Reviewed the changes in VSCode diff view
- [x] Staged the changes
- [x] Committed with a clear message
- [x] Pushed the feature branch to remote repository
- [x] Verified the branch exists remotely

## Key Takeaways

### Branch Naming Conventions

Use descriptive, consistent names:

**Good Examples:**
- `feature/add-sales-kpi`
- `feature/update-regional-dashboard`
- `fix/correct-date-filter`
- `refactor/centralize-measures`

**Bad Examples:**
- `my-changes` (too vague)
- `test` (not descriptive)
- `john-branch` (no context)
- `v2` (what changed in v2?)

### When to Create Feature Branches

Create a feature branch when you're:
- Adding a new visual or page
- Creating new measures or calculations
- Fixing a bug
- Refactoring existing logic
- Making any non-trivial change

**Don't create branches for:**
- Fixing typos in documentation (can commit to dev)
- Very minor cosmetic changes (team decision)

### Benefits You Just Experienced

- 🔒 **Isolation:** Your changes won't affect others until merged
- 👀 **Visibility:** Clear diff view shows exactly what changed
- ⏮️ **Reversibility:** Can discard changes or delete branch easily
- 📝 **Documentation:** Commit message explains the change
- 🔄 **Flexibility:** Can switch branches to work on something else

## Troubleshooting

### Problem: "Your branch is behind 'origin/main'"

**Solution:** Someone else pushed changes. Pull the latest:
```bash
git pull origin main
```

### Problem: Can't switch branches - uncommitted changes

**Solution:** Either commit or stash your changes:
```bash
# Option 1: Commit changes first
git commit -m "WIP: work in progress"

# Option 2: Stash changes temporarily
git stash
# Switch branches
git checkout other-branch
# Come back and restore stash
git checkout feature/add-regional-breakdown
git stash pop
```

### Problem: .pbip file won't open in Power BI

**Solution:**
- Ensure you're opening the `.pbip` file (not the folder)
- Check Power BI Desktop version (needs to support .pbip)
- Try closing and reopening Power BI Desktop

### Problem: Too many files changed

**Solution:** This is normal for .pbip! Power BI updates multiple JSON files. The important part is the diff shows your intended changes (the new visual/measure you added).

## Pro Tips

### Tip 1: Commit Often
Don't wait until you have 10 changes. Commit after each logical change:
- Added visual ✓ Commit
- Added measure ✓ Commit
- Changed layout ✓ Commit

### Tip 2: Use the Diff View
Always review diffs before committing. Catches mistakes and unintended changes.

### Tip 3: Branch from the Right Place
Always create feature branches from `dev` (or `main`), not from other feature branches:
```bash
# Good
git checkout dev
git pull
git checkout -b feature/new-feature

# Bad
git checkout feature/some-other-feature
git checkout -b feature/new-feature  # Wrong starting point!
```

### Tip 4: Keep Branches Short-Lived
Merge feature branches within a few days. Long-lived branches become harder to merge.

## Next Steps

Proceed to [Exercise 3: Pull Request](exercise3.md) to learn how to create a Pull Request for team review.

## Additional Resources

- [Git Branching Basics](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [VSCode Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Power BI DAX Reference](https://learn.microsoft.com/en-us/dax/)

---

**Time Estimate:** 5 minutes
**Difficulty:** ⭐ Beginner

**Questions?** Ask your workshop facilitator or refer to [docs/troubleshooting.md](../docs/troubleshooting.md)
