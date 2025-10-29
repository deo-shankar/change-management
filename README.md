# Power BI Workshop - Change Management & Git Integration

Welcome to the hands-on Power BI Change Management workshop!

## Workshop Overview

This repository contains the structure and materials for practicing Git-based version control with Power BI reports.

**Duration:** 1 hour
**Focus:** Change Management fundamentals + VSCode Power BI deployment

## Repository Structure

```
powerbi-workshop/
├── README.md                 # This file
├── .gitignore               # Git ignore patterns (ignores .pbix, keeps .pbip)
├── artifacts/               # Power BI reports (.pbip format)
│   └── SampleDashboard.pbip # Sample .pbip report for reference
│       ├── SampleDashboard.Dataset/
│       │   └── definition.pbidataset
│       └── SampleDashboard.Report/
│           └── definition.pbir
├── datasets/                # Sample datasets for exercises
│   └── sample-sales-data.csv
├── docs/                    # Workshop documentation
│   ├── setup-guide.md       # Environment setup instructions
│   ├── git-cheatsheet.md    # Quick Git reference
│   └── troubleshooting.md   # Common issues and solutions
└── exercises/               # Hands-on exercise guides
    ├── exercise1.md         # Clone & Baseline
    ├── exercise2.md         # Feature Branch
    ├── exercise3.md         # Pull Request
    ├── exercise4.md         # Review & Merge
    └── exercise5.md         # Deploy Pipeline
```

## Prerequisites

Before starting the workshop, ensure you have:

- [x] **Visual Studio Code** installed ([Download](https://code.visualstudio.com/))
- [x] **Git** installed and configured ([Download](https://git-scm.com/))
- [x] **Power BI Desktop** (latest version) ([Download](https://powerbi.microsoft.com/desktop/))
- [x] **Azure DevOps** or **GitHub** account with repository access
- [x] **Power BI Service** access with workspace permissions

## Quick Start

### 1. Clone This Repository

```bash
git clone <your-repository-url>
cd powerbi-workshop
```

### 2. Verify Your Setup

```bash
# Check Git version
git --version

# Check Git configuration
git config --global user.name
git config --global user.email
```

### 3. Open in VSCode

```bash
code .
```

### 4. Start the Workshop

Open the HTML workshop presentation:
- Navigate to the parent directory
- Open `change-management-1hour-workshop.html` in your browser

## Workshop Exercises

### Exercise 1: Clone & Baseline (5 minutes)
Create and baseline your first Power BI report in Git.

**Skills:** Git clone, commit, push, .pbip format

### Exercise 2: Feature Branch (5 minutes)
Create a feature branch and make changes to your report.

**Skills:** Git branch, checkout, staging changes

### Exercise 3: Pull Request (5 minutes)
Create a Pull Request for team review.

**Skills:** PR creation, descriptions, reviewer assignment

### Exercise 4: Review & Merge (5 minutes)
Review and merge your Pull Request.

**Skills:** Code review, merge strategies, conflict resolution

### Exercise 5: Deploy Pipeline (5 minutes)
Deploy your report through Power BI deployment pipeline.

**Skills:** Power BI Service, Git sync, deployment pipelines

## Key Concepts

### Change Management Benefits
- ✅ Complete audit trail of all changes
- ✅ Parallel development without conflicts
- ✅ Rollback capability
- ✅ Peer review process
- ✅ Controlled deployments (Dev → UAT → Prod)

### Git Workflow
```
Clone → Branch → Edit → Commit → Push → Pull Request → Merge → Deploy
```

### Power BI Integration
- **Old Format (.pbix):** Binary file, not Git-friendly ❌ (ignored by .gitignore)
- **New Format (.pbip):** Text-based, enables version control ✅ (tracked in Git)
- **Git Sync:** Power BI Service syncs with Git repository
- **Deployment Pipelines:** Automate Dev → UAT → Prod promotion

### Understanding .pbip Format
The `.pbip` format is a **folder-based project format** for Power BI:
- `SampleDashboard.pbip` - Main project file (JSON)
- `SampleDashboard.Dataset/` - Dataset definition (text-based)
- `SampleDashboard.Report/` - Report layout (text-based)

**Why .pbip is Git-friendly:**
- ✅ Text-based files that Git can track line-by-line
- ✅ Enables meaningful diffs and change tracking
- ✅ Supports merge conflict resolution
- ✅ Multiple developers can work on different parts

### .gitignore Configuration
The `.gitignore` file is configured to:
- ❌ **Ignore `.pbix` files** - Binary format that cannot be merged
- ✅ **Track `.pbip` files** - Text-based format for version control
- ❌ **Ignore temp files** - Cache, logs, and OS-specific files
- ❌ **Ignore credentials** - Never commit secrets or API keys

## Branching Strategy

```
main (Production)
  ↑
  | (deployment pipeline)
  |
uat (User Acceptance Testing)
  ↑
  | (Pull Request + merge)
  |
dev (Development/Integration)
  ↑
  | (Pull Request + merge)
  |
feature/* (Individual work)
```

## Best Practices

### DO's ✅
- Pull before starting work each day
- Commit frequently with clear messages
- Use feature branches for all changes
- Create Pull Requests for peer review
- Test in Dev before promoting to UAT
- Use meaningful branch names (e.g., `feature/add-sales-kpi`)

### DON'Ts ❌
- Don't commit directly to main/production branches
- Don't use vague commit messages (e.g., "updates")
- Don't ignore merge conflicts
- Don't work offline for days without syncing
- Don't bypass the Pull Request review process

## Commit Message Format

Use this format for clear, consistent commit messages:

```
[Type] Brief description (50 chars or less)

Optional detailed explanation of what and why.
```

**Types:**
- `[Feature]` - New functionality
- `[Fix]` - Bug fixes
- `[Refactor]` - Code restructuring
- `[Docs]` - Documentation changes
- `[Baseline]` - Initial version of a report

**Examples:**
```
[Feature] Add regional sales breakdown visual
[Fix] Correct date filter logic for Q4 reporting
[Baseline] Initial baseline of HR Dashboard
```

## Troubleshooting

### Common Issues

**Problem:** Git is not recognized as a command
**Solution:** Ensure Git is installed and added to your PATH

**Problem:** Cannot see .pbip format in Power BI Desktop
**Solution:** Update to the latest version of Power BI Desktop

**Problem:** Power BI Service won't sync with Git
**Solution:** Check workspace permissions and Git connection settings

**Problem:** Merge conflicts in .pbip files
**Solution:** See [troubleshooting.md](docs/troubleshooting.md) for resolution steps

For more detailed troubleshooting, see [docs/troubleshooting.md](docs/troubleshooting.md)

## Resources

### Documentation
- [Power BI Git Integration](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-git)
- [Git Official Documentation](https://git-scm.com/doc)
- [Power BI Deployment Pipelines](https://learn.microsoft.com/en-us/power-bi/create-reports/deployment-pipelines-overview)

### Learning Resources
- [GitHub Learning Lab](https://lab.github.com/)
- [Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials)
- [Power BI Project Format Overview](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview)

### Support
- **Technical Issues:** Contact your DevOps team
- **Process Questions:** Reach out to your Project Manager
- **Training:** Request additional workshops or coaching

## Post-Workshop Checklist

After completing the workshop:

- [ ] Practice with your own Power BI report
- [ ] Discuss adoption with your team/Project Manager
- [ ] Ensure all tools are properly configured
- [ ] Request repository access (if needed)
- [ ] Baseline at least one production report
- [ ] Complete a full workflow (branch → PR → merge → deploy)
- [ ] Share knowledge with teammates

## Success Metrics

Track your adoption progress:

| Metric | Target | Timeframe |
|--------|--------|-----------|
| Reports in version control | 100% of active reports | 3 months |
| Team members trained | 100% of DWBI developers | 1 month |
| Pull Requests per week | At least 5 | Ongoing |
| Reduction in production issues | 50% decrease | 6 months |
| Incident resolution time | 30% faster | 6 months |

## License

This workshop material is for internal training purposes.

## Feedback

Questions or feedback about this workshop? Contact your training coordinator or workshop facilitator.

---

**Good luck with your change management journey!** 🚀
