# Sales Performance Analysis
Find the dataset [HERE](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)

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
- **Condition:** Condition of the vehicle, possibly rated on a scale.
- **Odometer:** The mileage or distance traveled by the vehicle.
- **Color:** The color of the vehicle (e.g., white).
- **Interior:** The interior color of the vehicle (e.g., black).
- **Seller:** The seller of the vehicle.
- **MMR:** The Manheim Market Report (MMR) values.
- **Selling Price:** The selling price of the vehicle.
- **Sale Date:** The date the vehicle was sold including tay of the week and time.

### Data Preprocessing and Cleaning

The first step involed structuring the dataset into an Excel table. This makes the dataset easier to filter, manage, and sort.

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


### Outcome

After applying these transformations in Power Query, the dataset was reloaded into Excel with:

- All critical records intact and complete.  
- Optional fields standardized with placeholders.  
- The *Condition* field fully numeric, with `0` marking unknown values.  
- Date and time split into separate columns for easier grouping, filtering, and chronological analysis.  
- A consistent structure ready for reporting and visualization.

## Conclusion

### Summary
#### Key Financial Insights
