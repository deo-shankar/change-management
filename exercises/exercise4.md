# Exercise 4: Review & Merge Pull Request

**Duration:** 5 minutes
**Difficulty:** Beginner

## Objective

Learn how to review a Pull Request, provide feedback, approve changes, and merge the PR into the target branch.

## What You'll Learn

- Reviewing code changes in Pull Requests
- Adding review comments
- Approving Pull Requests
- Handling merge conflicts
- Completing the merge
- Cleaning up after merge

## Prerequisites

- [x] Completed Exercise 3 (Pull Request created)
- [x] Access to Azure DevOps or GitHub
- [x] Pull Request awaiting review

## The Review Process

```
Review Files → Add Comments → Request Changes OR Approve → Merge → Delete Branch
```

## Step-by-Step Instructions

### Step 1: Open the Pull Request

1. Navigate to your repository in Azure DevOps or GitHub
2. Go to **Pull requests** section
3. Click on your PR: "Add regional sales breakdown visual to Sales Dashboard"
4. You should see the PR detail page

### Step 2: Review the Overview

On the Overview/Conversation tab, review:
- **Title and Description:** Does it clearly explain the changes?
- **Reviewers:** Who is assigned?
- **Status Checks:** Are there any automated tests? (if configured)
- **Merge Conflicts:** Any conflicts that need resolution?

### Step 3: Review Changed Files

Click the **Files** (Azure DevOps) or **Files changed** (GitHub) tab.

You'll see all modified files with diffs:
- **Green lines (+):** Additions
- **Red lines (-):** Deletions
- **Gray lines:** Context (unchanged)

### Step 4: Understand the .pbip Changes

For Power BI .pbip files, you'll see JSON changes like:

```json
// Example: Adding a visual
{
  "type": "pieChart",
  "config": {
    "legend": "Region",
    "values": "Sales"
  }
}
```

**What to look for:**
- ✅ Changes match the PR description
- ✅ No unintended modifications
- ✅ No sensitive data or credentials
- ✅ Consistent formatting

### Step 5: Add Inline Comments

Practice adding comments:

**Azure DevOps:**
1. Hover over a line in the diff
2. Click the **comment icon** (💬)
3. Write your comment:
   ```
   Great addition! The pie chart will make regional analysis much easier.
   ```
4. Click **Comment**

**GitHub:**
1. Hover over a line number
2. Click the **+** icon that appears
3. Write your comment
4. Choose:
   - **Add single comment:** Standalone comment
   - **Start a review:** Group multiple comments (recommended)

### Step 6: Request Changes (If Needed)

If you spot issues:

**Example Comment:**
```
Could you change the pie chart to a donut chart for better readability?
Also, please add a data label showing percentages.
```

Then:
- **Azure DevOps:** Select "Wait for author" or "Rejected" status
- **GitHub:** Click "Request changes" when finishing review

The PR author would then:
1. Make the requested changes
2. Commit to the same feature branch
3. Push updates (PR automatically updates!)
4. Respond to comments

### Step 7: Approve the Pull Request

**For this workshop, approve the PR:**

**Azure DevOps:**
1. Click the **Approve** button (top-right or in review panel)
2. Optionally add a comment:
   ```
   Looks good! Approved for merge. ✅
   ```

**GitHub:**
1. Click **Review changes** button (top-right)
2. Select **Approve**
3. Write a summary comment:
   ```
   LGTM! (Looks Good To Me) Great work on the regional breakdown visual.
   ```
4. Click **Submit review**

### Step 8: Check for Merge Conflicts

Before merging, check the merge status:

**✅ No Conflicts:**
- You'll see: "This branch has no conflicts with the base branch"
- Proceed to merge!

**⚠️ Conflicts Detected:**
- You'll see: "This branch has conflicts that must be resolved"
- **Action:** Click "Resolve conflicts" and follow prompts
- (For this workshop, conflicts are unlikely - ask facilitator if this happens)

### Step 9: Choose Merge Strategy

There are different ways to merge:

**1. Merge Commit (Recommended for this workshop)**
- Creates a merge commit in the history
- Preserves all individual commits from feature branch
- Clear history of when feature was merged

**2. Squash Merge**
- Combines all feature branch commits into ONE commit
- Cleaner history
- Loses granular commit history

**3. Rebase and Merge**
- Replays feature commits on top of target branch
- Linear history
- More advanced

**For this workshop, use Merge Commit (the default).**

### Step 10: Complete the Merge

**Azure DevOps:**
1. Click **Complete** button (top-right)
2. A dialog appears with options:
   - ✅ Check "Delete feature/add-regional-breakdown after merging"
   - ✅ Keep "Merge (no fast-forward)" selected
   - ✅ Optionally customize merge commit message
3. Click **Complete merge**
4. Wait for merge to complete (usually instant)

**GitHub:**
1. Click **Merge pull request** button
2. Optionally edit the commit message
3. Click **Confirm merge**
4. After merge, click **Delete branch** button

### Step 11: Verify the Merge

**Check the target branch:**
1. Navigate to **Repos** → **Files** (Azure DevOps) or **Code** tab (GitHub)
2. Switch to the `dev` branch (or whatever your target was)
3. Navigate to `reports/SalesDashboard.Report/`
4. Verify your changes are now in the dev branch!

**Check commit history:**
1. Go to **Commits** view
2. You should see:
   - Your feature branch commits
   - A merge commit (e.g., "Merged PR 42: Add regional sales breakdown...")

### Step 12: Pull Latest Changes Locally

Now update your local repository:

**In VSCode:**
1. Open terminal (`Ctrl+``)
2. Switch to dev branch:
   ```bash
   git checkout dev
   ```
3. Pull the latest changes:
   ```bash
   git pull origin dev
   ```
4. Your local dev branch now has the merged changes!

**Verify locally:**
```bash
git log --oneline -5
```

You should see your feature commits and the merge commit.

### Step 13: Clean Up Local Feature Branch (Optional)

The remote feature branch is deleted, but your local copy still exists:

```bash
# View all branches
git branch -a

# Delete local feature branch (since it's merged)
git branch -d feature/add-regional-breakdown

# If that fails (not fully merged locally), force delete:
git branch -D feature/add-regional-breakdown
```

## Success Criteria

By the end of this exercise, you should have:

- [x] Reviewed the Pull Request files and changes
- [x] Added at least one review comment
- [x] Approved the Pull Request
- [x] Successfully merged the PR into dev branch
- [x] Deleted the remote feature branch
- [x] Pulled latest changes to local repository
- [x] Optionally cleaned up local feature branch

## Key Takeaways

### Why Code Review Matters

**Quality Control:**
- Catches bugs before they reach production
- Ensures adherence to coding standards
- Validates business logic

**Knowledge Sharing:**
- Team learns from each other's approaches
- New team members learn the codebase
- Spreads domain knowledge

**Collaboration:**
- Encourages team communication
- Builds shared ownership of code
- Improves team cohesion

### Review Checklist

When reviewing Power BI .pbip files, check:

- ✅ **Correctness:** Do the changes achieve the stated goal?
- ✅ **No Regressions:** Are existing features still working?
- ✅ **Performance:** Will this impact report load time?
- ✅ **Consistency:** Does it follow team conventions?
- ✅ **Security:** No exposed credentials or sensitive data?
- ✅ **Testing:** Has the author tested the changes?
- ✅ **Documentation:** Are complex logic or measures documented?

### Merge Conflict Resolution

**Conflicts happen when:**
- Two people edit the same file
- Two people edit nearby lines
- One person deletes what another modifies

**How to minimize conflicts:**
- Pull frequently from dev/main
- Keep PRs small and merge quickly
- Communicate with team about what you're working on
- Break large reports into modular components

### Post-Merge Best Practices

**After merging:**
1. ✅ Delete feature branch (keeps repo clean)
2. ✅ Pull latest changes locally
3. ✅ Verify changes in target branch
4. ✅ Update work items/tickets to "Done"
5. ✅ Notify stakeholders if needed

## Troubleshooting

### Problem: Can't merge - "Review required"

**Solution:**
- Your repository might have branch policies requiring approvals
- Get the required number of reviewers to approve
- Check **Branch policies** in repo settings

### Problem: Merge conflicts

**Solution:**
**Azure DevOps:**
1. Click **Resolve conflicts** button
2. Choose to resolve in web or VSCode
3. For each conflict, choose:
   - Keep source (your changes)
   - Keep target (their changes)
   - Keep both (merge manually)
4. Mark as resolved and complete merge

**GitHub:**
1. Click **Resolve conflicts** button
2. Edit the file in web editor
3. Remove conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
4. Keep the correct changes
5. Click **Mark as resolved**
6. Click **Commit merge**

### Problem: "This pull request is closed"

**Solution:**
- PR was already merged or closed
- Check the **Closed** or **Completed** tab to find it
- Can't merge again, but can view the history

### Problem: Accidentally merged with bugs

**Solution:**
- **Option 1:** Create a new PR to fix the bugs (recommended)
- **Option 2:** Revert the merge:
  ```bash
  git revert -m 1 <merge-commit-hash>
  ```
- Then create a new PR with the revert

## Pro Tips

### Tip 1: Review Within 24 Hours
Don't let PRs sit. Quick reviews keep development moving.

### Tip 2: Be Specific in Comments
Instead of:
- ❌ "This looks wrong"

Write:
- ✅ "The Sales measure should use SUM(), not AVERAGE(), based on requirements doc section 3.2"

### Tip 3: Praise Good Work
Don't only point out problems. Acknowledge clever solutions:
- "Nice approach using CALCULATE here!"
- "Great performance optimization!"

### Tip 4: Use "Suggest Changes" Feature (GitHub)
GitHub allows you to suggest specific code changes:
1. Click **+** on a line
2. Click **Add a suggestion** icon
3. Edit the code directly
4. Author can accept with one click!

### Tip 5: Separate "Must Fix" from "Nice to Have"
Use labels like:
- **🔴 Blocker:** Must fix before merge
- **🟡 Suggestion:** Nice to have, but not required
- **🔵 Question:** Asking for clarification

## Real-World Scenario

**Scenario:** Your team member submits a PR with a new KPI visual.

**You review and notice:**
1. The DAX formula has a minor error (wrong column reference)
2. The visual color scheme doesn't match company branding
3. There's a clever way they optimized the calculation

**Your review:**
```
Great work on the performance optimization in the Total Sales measure!

Findings:
🔴 BLOCKER: Line 45 - The measure references `Sales[Amt]` but the column is named `Sales[Amount]`
🟡 SUGGESTION: Consider using the company color palette (#FF6600) for consistency

Once the blocker is fixed, I'll approve. The optimization technique is excellent!
```

Author fixes the error, pushes update, you approve and merge. ✅

## Next Steps

Proceed to [Exercise 5: Deploy Pipeline](exercise5.md) to learn how to deploy your merged changes through the Power BI deployment pipeline.

## Additional Resources

- [Azure DevOps Pull Request Reviews](https://learn.microsoft.com/en-us/azure/devops/repos/git/review-pull-requests)
- [GitHub Pull Request Reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
- [Google Code Review Guidelines](https://google.github.io/eng-practices/review/reviewer/)

---

**Time Estimate:** 5 minutes
**Difficulty:** ⭐ Beginner

**Questions?** Ask your workshop facilitator or refer to [docs/troubleshooting.md](../docs/troubleshooting.md)
