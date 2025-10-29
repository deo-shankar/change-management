# Exercise 1: Clone Repository & Baseline Report

**Duration:** 5 minutes
**Difficulty:** Beginner

## Objective

Learn how to clone a Git repository, create a Power BI report in .pbip format, and commit it as a baseline version.

## What You'll Learn

- Cloning a Git repository in VSCode
- Creating and saving Power BI reports in .pbip format
- Staging and committing changes
- Pushing to remote repository
- Writing meaningful commit messages

## Prerequisites

- [ ] VSCode installed with Git support
- [ ] Power BI Desktop (latest version)
- [ ] Git configured with your name and email
- [ ] Access to repository (Azure DevOps or GitHub)

## Step-by-Step Instructions

### Step 1: Open VSCode

1. Launch Visual Studio Code
2. Close any existing folders/workspaces

### Step 2: Clone the Repository

**Option A: Using Command Palette**
1. Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
2. Type "Git: Clone" and select it
3. Enter your repository URL:
   ```
   https://dev.azure.com/your-org/project/_git/powerbi-workshop
   ```
   OR
   ```
   https://github.com/your-org/powerbi-workshop.git
   ```
4. Choose a local folder to clone into
5. When prompted, click "Open" to open the cloned repository

**Option B: Using Terminal**
1. Open VSCode terminal (`Ctrl+``)
2. Navigate to your desired parent directory:
   ```bash
   cd ~/Documents
   ```
3. Clone the repository:
   ```bash
   git clone https://dev.azure.com/your-org/project/_git/powerbi-workshop
   cd powerbi-workshop
   code .
   ```

### Step 3: Verify Repository Structure

In the VSCode Explorer panel, you should see:

```
powerbi-workshop/
├── README.md
├── .gitignore
├── artifacts/
│   └── SampleDashboard.pbip (sample - you can add your own)
├── datasets/
├── docs/
└── exercises/
```

### Step 4: Create Sample Data (Optional)

If you don't have a dataset ready, create a simple one in Power BI:

1. Open Power BI Desktop
2. Click "Enter Data" in the Home ribbon
3. Create a simple table:

   | Region | Product | Sales |
   |--------|---------|-------|
   | East   | Widget  | 10000 |
   | West   | Widget  | 15000 |
   | North  | Gadget  | 8000  |
   | South  | Gadget  | 12000 |
   | East   | Tool    | 6000  |
   | West   | Tool    | 9000  |

4. Name the table "SalesData"
5. Click "Load"

### Step 5: Create Visuals

1. Create a **Table** visual:
   - Drag all three fields (Region, Product, Sales) to the visual

2. Create a **Clustered Bar Chart**:
   - X-axis: Sales
   - Y-axis: Region
   - Legend: Product

3. Add a **Card** visual:
   - Field: Sales (will auto-sum)
   - Format as currency if desired

### Step 6: Save as .pbip Format

**IMPORTANT:** This is the key step for Git integration!

1. Click **File → Save As**
2. Navigate to your cloned repository's `artifacts/` folder:
   ```
   ~/Documents/powerbi-workshop/artifacts/
   ```
3. **File name:** `SalesDashboard`
4. **Save as type:** Select **"Power BI Project (*.pbip)"**
5. Click **Save**

You should now see a folder structure created:
```
artifacts/
└── SalesDashboard.pbip
    ├── SalesDashboard.Dataset/
    │   └── definition.pbidataset
    └── SalesDashboard.Report/
        └── definition.pbir
```

### Step 7: Review Changes in VSCode

1. Switch back to VSCode
2. Click the **Source Control** icon in the left sidebar (or press `Ctrl+Shift+G`)
3. You'll see many new files listed under "Changes"
4. Click on one of the files to see what's inside - notice it's text-based JSON!

### Step 8: Stage All Changes

1. Hover over "Changes" and click the **+** (plus) button
2. All files will move to "Staged Changes"
3. This means they're ready to be committed

**Alternative:** You can stage individual files by clicking the **+** next to each file

### Step 9: Write a Commit Message

In the message box at the top of the Source Control panel, write:

```
[Baseline] Initial baseline of Sales Dashboard

Created a simple sales dashboard with:
- Sample sales data (Region, Product, Sales)
- Table visual showing all data
- Bar chart for regional comparison
- Card visual for total sales
```

**Commit Message Best Practices:**
- First line: `[Type] Brief description` (50 chars or less)
- Blank line
- Detailed description of what and why

### Step 10: Commit the Changes

1. Click the **✓ Commit** button (or press `Ctrl+Enter`)
2. Your changes are now committed to your **local** repository
3. You'll see "No changes" in the Source Control panel

### Step 11: Push to Remote Repository

1. Click the **⋯** (three dots) menu in Source Control panel
2. Select **Push** (or **Sync Changes** if you see that option)
3. If prompted for credentials, enter your Azure DevOps/GitHub credentials
4. Wait for the push to complete

**Alternative:** Use the sync icon in the bottom-left status bar

### Step 12: Verify on Remote

1. Open your browser
2. Navigate to your Azure DevOps project or GitHub repository
3. Go to **Repos** (Azure DevOps) or **Code** (GitHub)
4. You should see your `artifacts/` folder with the new files
5. Click through to view the commit message and changed files

## Success Criteria

By the end of this exercise, you should have:

- [x] Cloned the repository to your local machine
- [x] Created a Power BI report with sample data
- [x] Saved the report in .pbip format
- [x] Staged all changes in Git
- [x] Committed with a meaningful message
- [x] Pushed to the remote repository
- [x] Verified the changes appear in Azure DevOps/GitHub

## Key Takeaways

### Why .pbip Format Matters
- Text-based files enable Git to track changes
- Can see exactly what changed (visuals, measures, etc.)
- Enables intelligent merging of changes from multiple developers

### Why Baseline Versions Are Important
- Establishes a "known good" starting point
- Enables rollback if changes cause issues
- Provides historical reference for future changes
- Ensures institutional knowledge is preserved

### Commit Messages
- Should explain **what** changed and **why**
- Use consistent format: `[Type] Description`
- Help team members understand changes without reading code

## Troubleshooting

### Problem: Can't find "Power BI Project (*.pbip)" option

**Solution:** Update Power BI Desktop to the latest version. The .pbip format was introduced in 2023.

### Problem: Git is not recognized in VSCode

**Solution:**
1. Ensure Git is installed: Download from https://git-scm.com/
2. Restart VSCode after installing Git
3. Check Git is in PATH: Open terminal and run `git --version`

### Problem: Authentication fails when pushing

**Solution:**
- **Azure DevOps:** Use Personal Access Token (PAT) instead of password
  - Generate PAT: User Settings → Personal Access Tokens
  - Use PAT as password when prompted
- **GitHub:** Use Personal Access Token
  - Generate: Settings → Developer settings → Personal access tokens
  - Use token as password

### Problem: Too many files to review

**Solution:** This is normal! .pbip creates many files. Focus on understanding the structure:
- `definition/` folder contains report structure
- JSON files are text-based and Git-trackable
- You don't need to review every file individually

## Next Steps

Proceed to [Exercise 2: Feature Branch](exercise2.md) to learn how to create a feature branch and make changes.

## Additional Resources

- [Power BI .pbip Format Documentation](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview)
- [VSCode Git Integration Guide](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Git Basics Tutorial](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

---

**Time Estimate:** 5 minutes
**Difficulty:** ⭐ Beginner

**Questions?** Ask your workshop facilitator or refer to [docs/troubleshooting.md](../docs/troubleshooting.md)
