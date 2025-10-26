# Exercise 3: Create Pull Request

**Duration:** 5 minutes
**Difficulty:** Beginner

## Objective

Learn how to create a Pull Request (PR) to merge your feature branch into the development branch, enabling team review and collaboration.

## What You'll Learn

- Creating Pull Requests in Azure DevOps or GitHub
- Writing effective PR titles and descriptions
- Assigning reviewers
- Understanding the PR review process
- Viewing file changes in web interface

## Prerequisites

- [x] Completed Exercise 2 (feature branch pushed to remote)
- [x] Access to Azure DevOps or GitHub repository
- [x] Changes committed and pushed to feature branch

## What is a Pull Request?

A **Pull Request (PR)** is a request to merge code from one branch into another. It provides:

- 📝 **Documentation:** Explains what changed and why
- 👥 **Collaboration:** Team members can review and discuss
- ✅ **Quality Control:** Catch bugs before they reach production
- 📚 **Knowledge Sharing:** Team learns from each other's code
- 🔍 **Accountability:** Clear record of who approved what

## Pull Request Workflow

```
You create PR → Team reviews → Discussion/changes → Approval → Merge
```

## Step-by-Step Instructions (Azure DevOps)

### Step 1: Navigate to Azure DevOps

1. Open your browser
2. Go to your Azure DevOps project:
   ```
   https://dev.azure.com/your-org/your-project
   ```
3. Sign in if prompted

### Step 2: Go to Pull Requests

1. In the left navigation, click **Repos**
2. Click **Pull requests**
3. You might see a banner at the top suggesting to create a PR for your recent branch - click it!

### Step 3: Create New Pull Request (If No Banner)

1. Click the **New pull request** button (top-right)
2. Configure the branches:
   - **Source branch:** `feature/add-regional-breakdown` (your feature)
   - **Target branch:** `dev` (or `main`)
3. The system will automatically check if branches can be merged

### Step 4: Add Pull Request Title

In the title field, write a concise, descriptive title:

**Good Examples:**
```
Add regional sales breakdown visual to Sales Dashboard
```

**Bad Examples:**
```
Updates            ❌ Too vague
Changes to report  ❌ Not specific
Fixed stuff        ❌ Unprofessional
```

### Step 5: Write Pull Request Description

Use this template for a comprehensive description:

```markdown
## Summary
Added a pie chart visual to the Sales Dashboard showing sales distribution across regions.

## Changes Made
- Added pie chart visual with Region (legend) and Sales (values)
- Positioned visual in the top-right of the dashboard
- Added title "Sales by Region" for clarity

## Why This Change?
This visual helps stakeholders quickly identify which regions are contributing most to total revenue, enabling better resource allocation decisions.

## Testing Completed
- ✅ Verified visual displays correctly in Power BI Desktop
- ✅ Confirmed data aggregation is accurate
- ✅ Tested interactivity with other visuals (cross-filtering)

## Screenshots (Optional)
[Attach screenshot of the new visual if helpful]

## Related Work Items
- Work Item #1234: Add regional analysis to dashboard
```

**Adapt this template to your specific changes!**

### Step 6: Assign Reviewers

1. In the **Reviewers** section, click **Add**
2. Select team members who should review:
   - Team lead or senior developer
   - Subject matter expert for the report
   - A peer for code review
3. In this workshop, you can:
   - Assign yourself (for practice)
   - Or skip this step if working solo

### Step 7: Link Work Items (Optional)

If your organization uses work items:
1. In the **Work items** section, click **Add link**
2. Search for related user stories, tasks, or bugs
3. Link them to the PR for traceability

### Step 8: Set Additional Options (Optional)

**Auto-complete:**
- Check "Complete pull request after all policies are met" if desired
- This auto-merges when all reviewers approve

**Delete branch:**
- Check "Delete feature/add-regional-breakdown after merging"
- Keeps repository clean

**Merge type:**
- Choose **Merge (no fast-forward)** (recommended)
- Creates a clear merge commit in history

### Step 9: Create the Pull Request

1. Click **Create** button
2. You'll be redirected to the PR detail page
3. Note the PR number (e.g., PR #42)

### Step 10: Review the PR Page

Explore the PR interface:

**Overview Tab:**
- PR title and description
- Reviewers and status
- Work items linked
- Comments and discussion

**Files Tab:**
- All changed files
- Side-by-side diff view
- Green = additions, Red = deletions

**Commits Tab:**
- All commits included in this PR
- Commit messages and authors

**Updates Tab:**
- History of changes to the PR

### Step 11: Review Changed Files

1. Click the **Files** tab
2. Browse through changed files
3. Notice the Power BI .pbip files showing JSON changes
4. You can see exactly what changed in the report definition!

### Step 12: Add a Comment (Practice)

1. Click on a specific line in a changed file
2. Click the **comment icon** (💬) that appears
3. Write a comment:
   ```
   This looks great! The pie chart will really help visualize regional performance.
   ```
4. Click **Comment** to post

---

## Step-by-Step Instructions (GitHub)

### Step 1: Navigate to GitHub

1. Open your browser
2. Go to your GitHub repository:
   ```
   https://github.com/your-org/powerbi-workshop
   ```
3. Sign in if prompted

### Step 2: Create Pull Request from Banner

After pushing your branch, GitHub usually shows a banner:
- **"feature/add-regional-breakdown had recent pushes"**
- Click **Compare & pull request** button

### Step 3: Create Pull Request Manually (If No Banner)

1. Click the **Pull requests** tab
2. Click **New pull request** button
3. Configure the branches:
   - **base:** `dev` (target branch)
   - **compare:** `feature/add-regional-breakdown` (your branch)
4. Click **Create pull request**

### Step 4: Add Pull Request Title and Description

**Title:**
```
Add regional sales breakdown visual to Sales Dashboard
```

**Description (using template):**
```markdown
## Summary
Added a pie chart visual to the Sales Dashboard showing sales distribution across regions.

## Changes Made
- Added pie chart visual with Region (legend) and Sales (values)
- Positioned visual in the top-right of the dashboard
- Added title "Sales by Region" for clarity

## Why This Change?
This visual helps stakeholders quickly identify which regions are contributing most to total revenue.

## Testing Completed
- ✅ Verified visual displays correctly
- ✅ Confirmed data aggregation
- ✅ Tested interactivity

## Screenshots
[Optional: Attach screenshot]
```

### Step 5: Assign Reviewers and Labels

**Reviewers:**
1. On the right sidebar, click **Reviewers**
2. Select team members
3. They'll be notified to review

**Labels (Optional):**
- Add labels like `enhancement`, `power-bi`, `dashboard`
- Helps categorize and filter PRs

**Projects (Optional):**
- Link to GitHub project board if used

### Step 6: Create the Pull Request

1. Click **Create pull request** button
2. You'll be taken to the PR page
3. Note the PR number (e.g., #15)

### Step 7: Review the PR Interface

Explore the tabs:

**Conversation:**
- Discussion thread
- Review comments
- Status checks

**Commits:**
- All commits in the PR
- Commit details

**Files changed:**
- Diff view of all changes
- Add inline comments

### Step 8: Review Files Changed

1. Click **Files changed** tab
2. Browse through the changes
3. Notice the .pbip JSON files
4. You can see the exact modifications!

### Step 9: Add a Comment (Practice)

1. Hover over a line of code
2. Click the **+** icon that appears
3. Write a comment and click **Add single comment**

---

## Success Criteria

By the end of this exercise, you should have:

- [x] Created a Pull Request in Azure DevOps or GitHub
- [x] Written a clear title and comprehensive description
- [x] Assigned reviewers (or understood how to)
- [x] Reviewed the Files/Changes view
- [x] Added at least one comment (practice)
- [x] Understood the PR workflow

## Key Takeaways

### Why Pull Requests Matter

**Before PRs (manual process):**
- Developer emails .pbix file
- No review process
- Changes go directly to production
- No discussion or feedback
- Mistakes slip through

**With PRs:**
- ✅ Structured review process
- ✅ Team discussion and feedback
- ✅ Quality control gate
- ✅ Knowledge sharing
- ✅ Audit trail of approvals

### Anatomy of a Good PR Description

1. **Summary:** What changed (1-2 sentences)
2. **Changes Made:** Bullet list of specific changes
3. **Why:** Business justification or problem being solved
4. **Testing:** What validation was done
5. **Screenshots:** Visual proof (especially for UI changes)
6. **Related Work:** Links to user stories, bugs, documentation

### PR Size Best Practices

**Good PR Size:**
- 1-3 related changes
- Can be reviewed in 15-30 minutes
- Clear, focused scope

**Too Large:**
- 10+ files changed
- Multiple unrelated features
- Takes hours to review

**Too Small:**
- Typo fixes (usually)
- Single-line changes (context-dependent)

**If your PR is too large:** Break it into smaller PRs, each with a clear scope.

### Review Etiquette

**As PR Author:**
- ✅ Respond to all comments
- ✅ Be open to feedback
- ✅ Make requested changes promptly
- ✅ Thank reviewers

**As Reviewer:**
- ✅ Be constructive, not critical
- ✅ Explain *why* you suggest changes
- ✅ Acknowledge good work
- ✅ Review within 24 hours

## Troubleshooting

### Problem: Can't see my branch in the dropdown

**Solution:**
- Ensure you pushed the branch: `git push -u origin feature/add-regional-breakdown`
- Refresh the web page
- Check you're in the correct repository

### Problem: "Merge conflicts detected"

**Solution:**
- This means someone else changed the same files
- You'll need to resolve conflicts (covered in advanced training)
- For now, ask your workshop facilitator for help

### Problem: No changes showing in PR

**Solution:**
- Verify you committed changes: `git log`
- Verify you pushed: `git push`
- Check you're comparing the correct branches

### Problem: Can't assign reviewers

**Solution:**
- You might not have permissions
- Reviewers might need to be added to the repository first
- For workshop purposes, this is optional

## Pro Tips

### Tip 1: Link to Work Items Early
Always link PRs to user stories or bugs. Makes it easy to track what work was done for what requirement.

### Tip 2: Use Draft PRs
If your work isn't ready for review yet:
- **Azure DevOps:** Create as "Draft"
- **GitHub:** Create as "Draft Pull Request"

This signals "work in progress" - reviewers won't be notified yet.

### Tip 3: Add Screenshots for Visual Changes
For Power BI reports, a screenshot of the new visual is worth a thousand words!

### Tip 4: Review Your Own PR First
Before assigning reviewers, review the Files tab yourself. Catch obvious mistakes early.

### Tip 5: Keep PRs Focused
One feature per PR. Don't mix:
- ❌ "Add visual AND fix bug AND refactor measures"
- ✅ "Add regional breakdown visual" (separate PR for bug, separate for refactor)

## Next Steps

Proceed to [Exercise 4: Review & Merge](exercise4.md) to learn how to review a Pull Request and merge it into the target branch.

## Additional Resources

- [Azure DevOps Pull Request Guide](https://learn.microsoft.com/en-us/azure/devops/repos/git/pull-requests)
- [GitHub Pull Request Guide](https://docs.github.com/en/pull-requests)
- [Code Review Best Practices](https://google.github.io/eng-practices/review/)

---

**Time Estimate:** 5 minutes
**Difficulty:** ⭐ Beginner

**Questions?** Ask your workshop facilitator or refer to [docs/troubleshooting.md](../docs/troubleshooting.md)
