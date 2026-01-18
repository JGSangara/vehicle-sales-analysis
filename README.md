# Vehicle Sales Analysis

![Dashboard Preview](dashboard_screenshot.png)

## 📊 Project Overview

Interactive Power BI dashboard analyzing vehicle sales data to track revenue performance, pricing trends, and market preferences. This project showcases Power BI and Power Query expertise through direct data import, transformation, and visualization without SQL dependency.

---

## 🎯 Business Objectives

- Track total revenue and sales performance across vehicle segments
- Identify top-performing brands and models
- Analyze market preferences (transmission types, vehicle conditions)
- Monitor pricing trends and average sale prices
- Understand inventory distribution by vehicle condition

---

## 📁 Data Source

**Dataset:** [Vehicle Sales Data](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data)  
**Total Records:** 558,837 vehicle transactions  
**Dataset Size:** 83 MB  
**Geographic Coverage:** United States automotive market

**Note:** Dataset not included in repository due to size. Download from Kaggle link above.

### Data Fields

- Year, Make, Model, Body Style
- Transmission Type, Vehicle Condition
- Selling Price, Odometer Reading
- VIN (Vehicle Identification Number)

---

## 🔄 Data Processing

### Power Query Transformation

Imported CSV directly into Power BI and applied transformations:

**Data Cleaning:**
- Renamed columns for clarity (e.g., `sellingprice` → `Selling_Price`, `vin` → `VIN`)
- Changed data types (Price to Currency, Year to Whole Number)
- Handled missing values in key fields (Make, Model, Price, VIN)
- Removed blank/null rows to ensure data quality
- Filtered outliers in pricing data (removed $0 and unrealistic values)

**Feature Engineering:**

Created calculated column to classify vehicle condition based on mileage:

```DAX
Vehicle Condition = 
SWITCH(
    TRUE(),
    'Vehicle Sales'[Odometer] < 30000, "Excellent",
    'Vehicle Sales'[Odometer] < 70000, "Very Good",
    'Vehicle Sales'[Odometer] < 100000, "Good",
    'Vehicle Sales'[Odometer] < 150000, "Fair",
    "Poor"
)
```

**DAX Measures:**

```DAX
Total Revenue = SUM('Vehicle Sales'[Selling_Price])

Average Sale Price = AVERAGE('Vehicle Sales'[Selling_Price])

Total Units Sold = DISTINCTCOUNT('Vehicle Sales'[VIN])
```

---

## 📈 Dashboard Metrics

### Key Performance Indicators

| KPI | Value | Insight |
|-----|-------|---------|
| **Total Sales Revenue** | $8.0B | Strong market performance |
| **Average Sale Price** | $13,610 | Mid-range price point |
| **Total Units Sold** | 550K | High transaction volume |

### Visualizations

1. **Top 5 Brands by Revenue** - Ford leads with significant market share
2. **Revenue by Transmission** - Automatic dominates (97% of sales)
3. **Revenue Trend Over Time** - Peak sales in 2015, gradual decline through 2015
4. **Top 5 Models by Revenue** - F-150 is top-selling model
5. **Revenue by Condition** - Most vehicles in "Very Good" condition
6. **Detailed Sales Overview** - Transaction-level data table

---

## 💡 Key Insights

### Market Leadership
✅ Ford dominates with highest revenue share  
✅ F-150 pickup truck is the best-selling individual model  
✅ Top 5 brands account for majority of market revenue

### Consumer Preferences
✅ **Automatic transmission preferred** - 97% of all sales  
✅ Manual transmission represents niche market (3%)  
✅ SUVs and trucks generate higher revenue than sedans

### Inventory Quality
✅ Most inventory in "Very Good" condition (high mileage but well-maintained)  
✅ Excellent condition vehicles command premium prices  
✅ Clear correlation between condition and pricing

### Market Trends
⚠️ **Sales peaked in 2015** - declining trend suggests market shift  
📈 Average sale price remains stable around $13-14K  
🚗 Pickup trucks (F-150, Silverado) drive highest revenue

### Business Recommendations
1. **Focus on Ford inventory** - Clear market leader with consistent demand
2. **Stock automatic transmissions** - Manual represents minimal market share
3. **Target mid-range pricing** - Sweet spot around $10-15K generates volume
4. **Emphasize vehicle condition** - Quality drives pricing power
5. **Invest in truck inventory** - SUVs and trucks outperform sedans

---

## 🛠️ Technical Skills Demonstrated

**Power Query:** Data import, transformation, column renaming, type conversion  
**DAX:** Calculated columns, measures (SUM, AVERAGE, DISTINCTCOUNT)  
**Power BI:** Dashboard design, visual selection, data modeling, formatting  
**Data Analysis:** Market segmentation, trend analysis, pricing analysis
