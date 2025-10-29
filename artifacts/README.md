# Artifacts Directory

This directory contains Power BI reports and other artifacts in Git-friendly formats.

## Current Contents

### SampleDashboard.pbip
A sample Power BI report in the `.pbip` (Power BI Project) format.

**Structure:**
```
SampleDashboard.pbip                    # Main project file (JSON)
├── SampleDashboard.Dataset/            # Dataset definition folder
│   ├── definition.pbidataset           # Dataset schema and data model
│   └── definition/                     # Additional dataset definitions
│       └── tables/
│           └── Sales.tmdl              # Sales table definition (TMDL format)
└── SampleDashboard.Report/             # Report layout folder
    └── definition.pbir                 # Report pages and visuals (JSON)
```

## Why .pbip Format?

The `.pbip` format is **Git-friendly** because:

- ✅ **Text-based files** - Git can track changes line by line
- ✅ **Readable diffs** - See exactly what changed in each commit
- ✅ **Merge support** - Multiple people can work on different parts
- ✅ **Version control** - Full history of all changes

## Opening .pbip Files

1. Ensure you have **Power BI Desktop** (latest version)
2. Double-click the `.pbip` file, or
3. Open Power BI Desktop → File → Open → Browse → Select `.pbip` file

## Creating New .pbip Files

1. Open Power BI Desktop
2. Create your report
3. File → Save As
4. Choose "Power BI Project (.pbip)" as the file type
5. Save in this `artifacts/` directory
6. Commit to Git!

## Important: .pbix vs .pbip

| Format | Type | Git-Friendly? | Use Case |
|--------|------|---------------|----------|
| **.pbix** | Binary (single file) | ❌ No | Quick sharing, legacy projects |
| **.pbip** | Text-based (folder) | ✅ Yes | Version control, team collaboration |

**Note:** The `.gitignore` file is configured to **ignore `.pbix` files** and **track `.pbip` files**.

## Adding Your Reports

During the workshop exercises, you will:
1. Create your own Power BI reports
2. Save them as `.pbip` format in this directory
3. Commit them to Git
4. Create branches and Pull Requests
5. Merge changes following the Git workflow

## Sample Dashboard

The included `SampleDashboard.pbip` demonstrates:
- Sales data table with 4 columns (Date, Product, Amount, Region)
- Table visual showing sales data
- Bar chart visual showing sales by product
- Data loaded from `../datasets/sample-sales-data.csv`

Feel free to explore, modify, and learn from this sample!
