# Exercise 5: Deploy via Power BI Deployment Pipeline

**Duration:** 5 minutes
**Difficulty:** Beginner-Intermediate

## Objective

Learn how to sync Git changes to Power BI Service workspace and deploy through the deployment pipeline from Development → UAT → Production.

## What You'll Learn

- Syncing Git repository with Power BI Service workspace
- Understanding deployment pipelines
- Deploying reports from Dev to UAT
- Deploying from UAT to Production
- Verifying deployments
- Managing environment-specific settings

## Prerequisites

- [x] Completed Exercise 4 (PR merged into dev branch)
- [x] Access to Power BI Service (app.powerbi.com)
- [x] Workspace permissions (Member or Admin role)
- [x] Deployment pipeline configured (or understand the concept)

## What is a Deployment Pipeline?

A **Deployment Pipeline** is a Power BI Service feature that automates the promotion of content across environments:

```
Development → User Acceptance Testing (UAT) → Production
```

**Benefits:**
- 🔒 Controlled promotion process
- 🧪 Testing stage before production
- 🔄 Consistent deployment workflow
- ⚡ One-click deployments
- 🎯 Environment-specific configurations

## Step-by-Step Instructions

### Step 1: Log into Power BI Service

1. Open your browser
2. Navigate to: https://app.powerbi.com
3. Sign in with your organizational account
4. Wait for Power BI Service to load

### Step 2: Navigate to Development Workspace

1. In the left navigation pane, find **Workspaces**
2. Click on your Development workspace (e.g., "SalesDashboard_Dev")
3. You should see existing reports, datasets, and dashboards

### Step 3: Access Git Integration

**If Git is already connected:**
1. Look for the **Source control** icon in the workspace toolbar
2. Or find **Workspace settings** → **Git integration**

**If Git is NOT connected (Admin setup required):**
1. Click **Workspace settings** (gear icon)
2. Go to **Git integration** tab
3. Click **Connect**
4. Select your repository and branch (e.g., Azure DevOps, `dev` branch)
5. Click **Connect**
6. (In a real scenario, this is done by workspace admin)

### Step 4: Sync Git Changes to Workspace

1. Click **Source control** button in the workspace toolbar
2. You'll see a panel showing:
   - **Uncommitted changes:** Changes in workspace not in Git
   - **Incoming changes:** Changes in Git not yet in workspace
3. You should see your merged PR changes under "Incoming changes"
4. Review the changes listed
5. Click **Update all** or **Sync**
6. Wait for sync to complete (usually 10-30 seconds)

**What happens during sync:**
- Power BI pulls latest commits from Git
- Converts .pbip files to .pbix format
- Updates reports and datasets in workspace
- Maintains existing data connections

### Step 5: Verify Updated Report in Dev Workspace

1. After sync completes, find your **Sales Dashboard** report
2. Click on it to open
3. Verify your new visual (pie chart, measure, slicer, etc.) appears
4. Test the report:
   - ✅ Visual displays correctly
   - ✅ Data is accurate
   - ✅ Interactions work (cross-filtering)
   - ✅ No error messages

### Step 6: Open Deployment Pipelines

**Access Pipelines:**
1. In the left navigation, click **Deployment pipelines** icon
   - (Icon looks like three connected circles)
2. If you don't see it, click **Workspaces** → **Deployment pipelines**
3. Select your pipeline (e.g., "DWBI-Sales-Pipeline")

**If no pipeline exists (Admin creates):**
- Click **Create a pipeline**
- Name it (e.g., "Sales Dashboard Pipeline")
- Assign workspaces to stages:
  - **Development:** SalesDashboard_Dev
  - **Test:** SalesDashboard_UAT
  - **Production:** SalesDashboard_Prod

### Step 7: Review Pipeline Structure

You'll see three stages:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Development │ →  │     Test    │ →  │ Production  │
│    (Dev)    │    │    (UAT)    │    │    (Prod)   │
└─────────────┘    └─────────────┘    └─────────────┘
```

Each stage shows:
- Connected workspace
- Reports in that stage
- Deployment status
- Compare with previous stage

### Step 8: Compare Dev and UAT

1. In the **Development** stage, find your Sales Dashboard
2. Look for indicators:
   - **Green checkmark:** Deployed to next stage
   - **Orange icon:** Differences from next stage
   - **Red icon:** Not deployed to next stage
3. Click **Compare** (if available) to see differences
4. You should see your new visual is in Dev but not UAT

### Step 9: Deploy to UAT

**Deploy:**
1. In the Development stage, select your **Sales Dashboard** report
   - Check the checkbox next to it
   - (You can also select the dataset if changed)
2. Click the **Deploy** button or arrow pointing to Test stage
3. A dialog appears showing what will be deployed:
   - Reports
   - Datasets
   - Dashboards
   - Dataflows (if any)
4. Review the list
5. Click **Deploy**
6. Wait for deployment to complete (30 seconds - 2 minutes)

**Monitor Progress:**
- You'll see a progress indicator
- Wait for "Deployment successful" message

### Step 10: Verify in UAT Workspace

**Navigate to UAT:**
1. Go back to **Workspaces**
2. Click on your UAT workspace (e.g., "SalesDashboard_UAT")
3. Find the Sales Dashboard report
4. Open it

**Verify:**
- ✅ New visual appears
- ✅ Report matches Dev version
- ✅ Data refreshes correctly (if dataset was deployed)

**In a real scenario:**
- UAT users would now test the report
- Stakeholders would validate functionality
- Testing might take hours/days
- Feedback is provided via work items
- Only after UAT approval do you proceed to Prod

### Step 11: Deploy to Production (Demonstration)

**⚠️ WARNING:** In real scenarios, deploying to Production requires:
- ✅ UAT sign-off
- ✅ Change approval board (CAB) approval
- ✅ Scheduled deployment window
- ✅ Stakeholder notification
- ✅ Rollback plan

**For this workshop (demonstration only):**

1. Return to the **Deployment pipeline**
2. In the **Test** stage, select your Sales Dashboard
3. Click the **Deploy** button or arrow pointing to Production
4. Review what will be deployed
5. (In real scenario, you'd check all the approvals first)
6. Click **Deploy**
7. Wait for deployment to complete

### Step 12: Verify in Production Workspace

1. Navigate to **Workspaces** → Production workspace
2. Open the Sales Dashboard
3. Verify:
   - ✅ All changes deployed correctly
   - ✅ Report is live for end users
   - ✅ Data connections are correct (prod data, not test data)

### Step 13: Notify Stakeholders (Real Scenario)

After production deployment:
1. Send email to stakeholders:
   ```
   Subject: Sales Dashboard Updated - Regional Breakdown Added

   Hi Team,

   The Sales Dashboard has been updated with a new regional breakdown visual.

   Changes:
   - Added pie chart showing sales distribution by region
   - This enables quick identification of top-performing regions

   Access: [Link to report]

   Let me know if you have any questions!
   ```

2. Update release notes or wiki
3. Mark work items as "Done"
4. Close the deployment ticket

## Success Criteria

By the end of this exercise, you should have:

- [x] Synced Git changes to Power BI Dev workspace
- [x] Verified report updated in Dev workspace
- [x] Accessed deployment pipeline
- [x] Deployed report from Dev to UAT
- [x] Verified deployment in UAT workspace
- [x] Understood Production deployment process
- [x] (Optional) Deployed to Production in demo environment

## Key Takeaways

### Benefits of Deployment Pipelines

**Without Pipelines:**
- Manual copy-paste of reports
- Error-prone
- Inconsistent
- No audit trail
- Risky for production

**With Pipelines:**
- ✅ One-click deployment
- ✅ Consistent process
- ✅ Audit trail of deployments
- ✅ Reduced errors
- ✅ Environment-specific configs

### Three-Stage Model

**Development (Dev):**
- Where developers work
- Frequent changes
- Connected to Git
- Safe to experiment

**User Acceptance Testing (UAT):**
- Where business users validate
- Stable for testing
- Test data or subset of prod data
- Approval gate before prod

**Production (Prod):**
- What end users see
- High stability requirement
- Live business data
- Change control process

### Deployment Best Practices

**Do's:**
- ✅ Test thoroughly in Dev before deploying
- ✅ Get UAT sign-off before Prod deployment
- ✅ Deploy during off-hours (if possible)
- ✅ Have a rollback plan
- ✅ Document deployment steps
- ✅ Notify stakeholders of changes

**Don'ts:**
- ❌ Deploy directly to Prod (skip UAT)
- ❌ Deploy on Friday afternoons
- ❌ Deploy without testing
- ❌ Deploy without approvals
- ❌ Make changes directly in Prod workspace

### Environment-Specific Settings

Deployment pipelines support **deployment rules** for:
- **Data source connections:** Dev database → Prod database
- **Parameters:** Different values per environment
- **Credentials:** Separate auth per environment

Example:
```
Dev:  SQL Server = dev-sql.company.com
UAT:  SQL Server = uat-sql.company.com
Prod: SQL Server = prod-sql.company.com
```

Pipelines automatically swap these during deployment!

## Troubleshooting

### Problem: "Source control" button not visible

**Solution:**
- Ensure workspace is connected to Git
- Check workspace permissions (must be Member or Admin)
- Verify Git integration is enabled for the organization

### Problem: Sync fails with error

**Solution:**
- Check Git branch is accessible
- Verify .pbip files are valid (not corrupted)
- Ensure workspace capacity is running (not paused)
- Check for large file size issues

### Problem: Can't deploy to next stage

**Solution:**
- Verify you have permissions on target workspace
- Check deployment pipeline is configured correctly
- Ensure target workspace is assigned to pipeline stage
- Look for error messages explaining the block

### Problem: Dataset not refreshing after deployment

**Solution:**
- Check data source credentials in target workspace
- Verify gateway connection (if using on-prem data)
- Manually trigger refresh: Dataset → Refresh now
- Check refresh history for error messages

### Problem: Report looks different in UAT/Prod

**Solution:**
- Verify dataset was deployed along with report
- Check data source connections (might be cached)
- Clear browser cache and refresh
- Verify deployment rules applied correctly

## Pro Tips

### Tip 1: Deploy Dataset First
If you changed both report and dataset:
1. Deploy dataset first
2. Test dataset refresh
3. Then deploy report
This catches data issues early.

### Tip 2: Use Deployment Rules
Set up deployment rules to automatically change:
- Connection strings
- Parameters
- Credentials
This prevents manual post-deployment changes.

### Tip 3: Incremental Deployment
Don't deploy everything at once:
- Start with one report
- Verify it works
- Then deploy related reports/dashboards
Reduces risk of mass failure.

### Tip 4: Schedule Deployments
For production deployments:
- Pick low-usage times (evenings, weekends)
- Notify users in advance
- Have support available during deployment
- Monitor for issues after deployment

### Tip 5: Keep Environments in Sync
Regularly deploy from Dev → UAT → Prod to avoid drift.
Don't let UAT fall months behind Dev.

## Real-World Scenario

**Scenario:** You've added a new KPI visual to the Executive Dashboard.

**Workflow:**
1. **Day 1, 10 AM:** Merge PR to `dev` branch after code review
2. **Day 1, 10:15 AM:** Sync Git to Dev workspace, verify visual
3. **Day 1, 11 AM:** Deploy to UAT workspace
4. **Day 1, 2 PM:** Email business stakeholders: "New KPI ready for UAT"
5. **Day 2-3:** Business users test in UAT, provide feedback
6. **Day 4:** UAT sign-off received
7. **Day 4, 6 PM:** Deploy to Production (off-hours)
8. **Day 4, 6:30 PM:** Verify production deployment, monitor for issues
9. **Day 5, 8 AM:** Email users: "New KPI now live"

**Total time:** 4 days (includes UAT testing)
**Deployment time:** 5 minutes per stage

## Next Steps

Congratulations! You've completed all five exercises and experienced the full change management workflow for Power BI:

✅ **Exercise 1:** Cloned repository and baselined a report
✅ **Exercise 2:** Created feature branch and made changes
✅ **Exercise 3:** Created Pull Request for review
✅ **Exercise 4:** Reviewed and merged PR
✅ **Exercise 5:** Deployed through pipeline

**What to do next:**
1. Complete the workshop debrief session
2. Review [docs/git-cheatsheet.md](../docs/git-cheatsheet.md) for quick reference
3. Practice the workflow with your own reports
4. Share knowledge with your team
5. Start adopting this process in your projects

## Additional Resources

- [Power BI Deployment Pipelines Overview](https://learn.microsoft.com/en-us/power-bi/create-reports/deployment-pipelines-overview)
- [Power BI Git Integration](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-git)
- [Deployment Pipeline Best Practices](https://learn.microsoft.com/en-us/power-bi/create-reports/deployment-pipelines-best-practices)

---

**Time Estimate:** 5 minutes
**Difficulty:** ⭐⭐ Beginner-Intermediate

**Congratulations on completing the workshop!** 🎉

**Questions?** Ask your workshop facilitator or refer to [docs/troubleshooting.md](../docs/troubleshooting.md)
