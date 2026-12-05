# Sales Performance Analysis
Find the dataset [HERE](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)

<img width="1868" height="1163" alt="Screenshot 2026-12-05 at 09-00-42 Vehicle Financial Analysis dashboard pdf" src="https://github.com/user-attachments/assets/cd3b5d2e-8bd0-4cd0-adc8-12678f97fe89" />


## Overview
Sales analysis is the process of examining transactional data to understand how products, customers, and stores contribute to overall business performance. By analyzing sales records, organizations can identify trends, measure profitability, and uncover opportunities for growth. 

When sales performance analysis is used effectively, it serves as a powerful tool to drive growth, increase revenue, and enhance overall team performance. By consistently measuring and evaluating key performance metrics, sales leaders can identify what works, what doesn’t, and where opportunities for improvement lie; they create a feedback loop that helps continuously improve the sales process.

## Objective
The objective of this project is to transform raw, inconsistent retail sale data into meaningful insights through cleaning and analysis. By addressing duplicates, missing values, and formatting errors, the dataset will be prepared for reporting and visualization. 

### Exploratory Analysis
The "Vehicle Sales and Market Trends Dataset" provides a comprehensive collection of information pertaining to the sales transactions of various vehicles. This dataset encompasses details such as the year, make, model, trim, body type, transmission type, VIN (Vehicle Identification Number), state of registration, condition rating, odometer reading, exterior and interior colors, seller information, Manheim Market Report (MMR) values, selling prices, and sale dates.

- **Year:** The manufacturing year of the vehicle.
- **Make:** The brand or manufacturer of the vehicle.
- **Model:** The specific model of the vehicle.
- **Trim:** Additional designation for the vehicle model.
- **Body:** The body type of the vehicle (e.g., SUV, Sedan).
- **Transmission:** The type of transmission in the vehicle (e.g., automatic).
- **VIN**: Vehicle Identification Number, a unique code for each vehicle.
- **State:** The state where the vehicle is registered.
- **Condition:** Condition of the vehicle, on a scale of 0 - 49.
- **Odometer:** The mileage or distance traveled by the vehicle.
- **Color:** The color of the vehicle (e.g., white).
- **Interior:** The interior color of the vehicle (e.g., black).
- **Seller:** The seller of the vehicle.
- **MMR:** The Manheim Market Report (MMR) values.
- **Selling Price:** The selling price of the vehicle.
- **Sale Date:** The date the vehicle was sold including day of the week and time.

### Data Preprocessing and Cleaning

The first step involved structuring the dataset into an Excel table. This makes the dataset easier to filter, manage, and sort.

<img width="267" height="161" alt="image" src="https://github.com/user-attachments/assets/7f2a6b72-4e6c-4018-975f-850996fa0a11" />

After applying Excel's duplicate detection, no duplicates were found. 

<img width="243" height="145" alt="image" src="https://github.com/user-attachments/assets/feb5750c-16ec-4700-9c32-f6e88f5c22c8" />

### Handling Missing Values with Power Query

Given the dataset size of 558,838 rows, Power Query was used to efficiently identify and quantify missing values. The dataset was loaded into Power Query, where the Column Quality and Column Profile tools provided a summary of valid, error, and empty values across all fields. 

The following counts of missing values were identified:
- **Year:** 0
- **Make:** 10,301
- **Model:** 72
- **Trim:** 10,651
- **Body:** 13,195
- **Transmission:**  65,352
- **VIN:** 4
- **State:** 0
- **Condition:** 11,820 
- **Odometer:** 94
- **Color:** 749
- **Interior:** 749
- **Seller:** 0
- **MMR**: 38
- **Selling Price:** 12
- **Sale Date:** 12

These counts highlight where data gaps exist, particularly in fields such as Make, Trim, Body, Transmission, and Condition, which contain a significant number of missing entries. 

#### Strategy Applied

- Critical Fields (Removed Nulls) : Rows with missing values in VIN, Selling Price, and Sale Date were removed. These fields are essential for uniquely identifying transactions and ensuring accurate reporting.
- *Condition* Field (Numeric Replacement): Since the Condition column is a numeric scale ranging from 1 to 49, nulls were replaced with the numeric value `0`, representing “Unknown.”

  <img width="878" height="330" alt="image" src="https://github.com/user-attachments/assets/b9416068-931e-4f5d-b73f-f82b3a105176" />

- Optional Fields (Replaced Nulls): For descriptive fields such as Trim, Body, Transmission, Color, and Interior nulls were replaced with the placeholder value “Unknown”. This preserved the dataset size while maintaining clarity.

  <img width="878" height="372" alt="image" src="https://github.com/user-attachments/assets/c4bf48f1-4076-486c-b87a-ab2a3f8b50e0" />

- Non-Critical Fields (Kept as-is): Fields with very low null counts (e.g., Odometer, MMR, Model) were retained with blanks, as their absence did not materially affect analysis.


### Date Transformation
The original dataset contained sale date in this format:
```
Wed Feb 04 2015 04:30:00 GMT -0800 (PST)
```
To make the data easier to analyze, the column was transformed in Power Query by splitting it into separate components.

<img width="878" height="562" alt="image" src="https://github.com/user-attachments/assets/a959598a-1ff2-4994-a7c0-4bc9ab8919cb" />

The resulting columns were renamed to:
- SaleDayOfWeek
- SaleMonth
- SaleDay
- SaleYear
- SaleTime
  
**Before (original timestamp column):**
| Timestamp |
|------------------------------------------|
| Wed Feb 04 2015 04:30:00 GMT -0800 (PST) |

  **After (split into separate columns):**
| SaleDayOfWeek | SaleMonth | SaleDay | SaleYear | SaleTime | 
|-----------|-------|-----|------|----------|
| Wed | Feb | 04 | 2015 | 04:30:00 |

### Mapping Table Standardization

In addition to handling missing values and transforming dates, the dataset contained inconsistent entries in the Make column (e.g., “GMC Truck,” “Chev Truck,” “Mercedes-B,” “Vw,” “Landrover”). These variations would fragment analysis if left uncorrected.

To address this, a mapping table was created in Excel with two fields:

- Make: the raw, inconsistent values.
- StandardName: the unified brand name (e.g., “GMC Truck” tp “GMC”, “Mercedes-B” to “Mercedes-Benz”).

<img width="876" height="790" alt="image" src="https://github.com/user-attachments/assets/3ef183c9-470e-440a-8fd1-409a9f3c543a" />

### Outcome and Final Schema

After applying these transformations in Power Query, the dataset was reloaded into Excel with:

- All critical records intact and complete.  
- Optional fields standardized with placeholders.  
- The *Condition* field fully numeric, with `0` marking unknown values.  
- Date and time split into separate columns for easier grouping, filtering, and chronological analysis.
- Make column standardized via mapping table, eliminating duplicate brand variations
- A consistent structure ready for reporting and visualization.

| Column        | Transformation Applied                                | Purpose / Notes                          |
|---------------|--------------------------------------------------------|------------------------------------------|
| Year          | No missing values                                      | Used for yearly trend analysis            |
| Make          | Standardized via mapping table (e.g., GMC Truck to GMC) | Ensures consistent brand aggregation      |
| Model         | Retained blanks                                        | Descriptive, low null count               |
| Trim          | Nulls replaced with "Unknown"                          | Preserves dataset size                    |
| Body          | Nulls replaced with "Unknown"                          | Standardized descriptive field            |
| Transmission  | Nulls replaced with "Unknown"                          | High null count handled with placeholder  |
| VIN           | Rows with nulls removed                                | Critical unique identifier                |
| State         | No missing values                                      | Used for geographic analysis              |
| Condition     | Nulls replaced with 0 ("Unknown")                      | Numeric scale 1–49, standardized          |
| Odometer      | Retained blanks                                        | Low null count, numeric field             |
| Color         | Nulls replaced with "Unknown"                          | Descriptive field                         |
| Interior      | Nulls replaced with "Unknown"                          | Descriptive field                         |
| Seller        | No missing values                                      | Source of transaction                     |
| MMR           | Retained blanks                                        | Low null count, numeric field             |
| Selling Price | Rows with nulls removed                                | Critical for revenue analysis             |
| Sale Date     | Rows with nulls removed; split into components         | Transformed into DayOfWeek, Month, Year, Time |

## Conclusion

### Summary

The dataset reflects a large‑scale automotive sales environment with strong throughput and a diverse mix of makes, conditions, and regions.
- Total Revenue: $7.61B
- Vehicles Sold: 558,796
- Average Selling Price: $13,600

### Top 5 Makes by Revenue

| Make      | Revenue          |
|-----------|------------------|
| Ford      | $1,362,566,432   |
| Chevrolet | $723,371,949     |
| Nissan    | $633,703,805     |
| Toyota    | $489,089,925     |
| BMW       | $446,509,513     |
| **Grand Total** | **$3,655,241,624** |

Ford alone contributes ~37% of all revenue, outperforming every other make by a wide margin. Chevrolet, Nissan, and Toyota form a strong mid‑tier cluster, while BMW leads the premium segment.

### Revenue by Month (2014–2015)

| Month | 2014 Revenue | 2015 Revenue     |
|-------|--------------|------------------|
| Jan   | $3,204,525   | $1,868,476,267   |
| Feb   | $10,500      | $2,218,852,327   |
| Mar   | —            | $622,105,273     |
| Apr   | —            | $14,799,755      |
| May   | —            | $752,163,556     |
| Jun   | —            | $1,499,835,715   |
| Jul   | —            | $22,069,764      |
| Dec   | $604,434,205 | —                |

2015 shows massive revenue expansion, with multiple months exceeding $1B. This suggests a major operational scale‑up or a shift in sourcing strategy.

### Day-of-Week Sales Behavior
| Day | VIN Count |
|-----|-----------|
| Sun | 142       |
| Mon | 15,769    |
| Tue | 163,948   |
| Wed | 166,069   |
| Thu | 153,750   |
| Fri | 59,111    |
| Sat | 7         |

Sales are overwhelmingly concentrated Tuesday–Thursday, accounting for ~85% of all transactions. Weekend activity is nearly nonexistent, indicating a wholesale or auction‑driven environment.

### Average Selling Price by Region

| Region | Avg Selling Price |
|--------|--------------------|
| ON     | $17,812.62        |
| TN     | $17,009.74        |
| PA     | $15,976.30        |
| CO     | $15,877.80        |
| NV     | $15,097.77        |
| MI     | $14,886.22        |
| IL     | $14,792.15        |
| CA     | $14,505.90        |
| MO     | $14,466.19        |
| OH     | $14,406.62        |

Average selling price ranges from $6K to $18K, showing strong regional variation. High‑price regions (ON, TN, PA, CO) likely reflect newer or higher‑value inventory, while low‑price regions (NM, MA, OK) may skew toward older or lower‑condition vehicles.

### Key Insights
- Ford is the primary revenue driver and should be a strategic focus.
- 2015 is the breakout year, showing massive operational expansion.
- Sales behavior is weekday‑centric, consistent with auction or wholesale environments.
- Geographic pricing differences highlight opportunities for targeted sourcing and pricing strategies.
- Condition scores cluster in mid‑range values, typical for wholesale inventory.
