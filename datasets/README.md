# Sample Datasets

This folder contains sample datasets for use in workshop exercises.

## Available Datasets

### sample-sales-data.csv

**Description:** Sample sales data for a fictional company selling widgets, gadgets, and tools across four regions.

**Columns:**
- `Date` - Transaction date (YYYY-MM-DD format)
- `Region` - Geographic region (East, West, North, South)
- `Product` - Product name (Widget A/B, Gadget A/B, Tool A/B)
- `SalesRep` - Sales representative name
- `Quantity` - Number of units sold
- `UnitPrice` - Price per unit ($)
- `TotalSales` - Total sales amount (Quantity × UnitPrice)

**Data Range:** January 2024 - March 2024

**Record Count:** 50 transactions

**Use Cases:**
- Creating simple dashboards
- Practicing data modeling
- Building KPI visuals
- Testing Git workflows with Power BI

## How to Use

### Method 1: Enter Data (Quickest for workshop)

1. Open Power BI Desktop
2. Click **Enter Data** in Home ribbon
3. Copy data from CSV file
4. Paste into table
5. Name table "SalesData"
6. Click **Load**

### Method 2: Import from CSV

1. Open Power BI Desktop
2. Click **Get Data** → **Text/CSV**
3. Navigate to this folder
4. Select `sample-sales-data.csv`
5. Click **Load**

### Method 3: Copy to Your Location

1. Copy `sample-sales-data.csv` to a location on your computer
2. In Power BI, connect using **Get Data** → **Text/CSV**
3. Navigate to your copy of the file

**Note:** For Git-based workflows, it's better to use database connections or keep data sources external to avoid large repository sizes.

## Sample Measures

Here are some sample DAX measures you can create with this dataset:

```DAX
Total Sales = SUM(SalesData[TotalSales])

Total Quantity = SUM(SalesData[Quantity])

Average Unit Price = AVERAGE(SalesData[UnitPrice])

Number of Transactions = COUNTROWS(SalesData)

Average Sale Amount = AVERAGE(SalesData[TotalSales])

Sales by Region =
CALCULATE(
    SUM(SalesData[TotalSales]),
    ALLEXCEPT(SalesData, SalesData[Region])
)

Top Product =
TOPN(
    1,
    VALUES(SalesData[Product]),
    [Total Sales],
    DESC
)
```

## Sample Visuals to Create

Try creating these visuals for your practice dashboard:

1. **Card Visual:**
   - Display: Total Sales
   - Format as currency

2. **Clustered Bar Chart:**
   - X-axis: TotalSales
   - Y-axis: Region
   - Shows sales by region

3. **Pie Chart:**
   - Legend: Product
   - Values: TotalSales
   - Shows product mix

4. **Line Chart:**
   - X-axis: Date
   - Y-axis: TotalSales
   - Shows sales trend over time

5. **Table:**
   - Columns: SalesRep, Product, Region, TotalSales
   - Detailed transaction view

6. **Slicer:**
   - Filter by: Region or Product
   - Enables interactive filtering

## Tips for Workshop

- **Start Simple:** Use just the Enter Data method for Exercise 1
- **Keep it Small:** You don't need all rows - 10-15 rows is enough
- **Focus on Git:** The data is just a vehicle for learning version control
- **No Refresh Needed:** For workshop purposes, static data is fine

## Adding Your Own Data

Feel free to create your own sample datasets for practice:

```csv
Date,Category,Value
2024-01-01,A,100
2024-01-02,B,200
2024-01-03,C,150
```

The key is having data that allows you to create visuals and practice the Git workflow!

---

**Need help?** Refer to [Exercise 1](../exercises/exercise1.md) for step-by-step instructions on using this data.
