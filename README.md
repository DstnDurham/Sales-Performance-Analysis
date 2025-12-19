# Sales Performance Analysis
Find the dataset [HERE](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)

## Overview
Sales analysis is the process of examining transactional data to understand how products, customers, and stores contribute to overall business performance. By analyzing sales records, organizations can identify trends, measure profitability, and uncover opportunities for growth. 

When sales performance analysis is used effectively, it serves as a powerful tool to drive growth, increase revenue, and enhance overall team performance. By consistently measuring and evaluating key performance metrics, sales leaders can identify what works, what doesn’t, and where opportunities for improvement lie; they create a feedback loop that helps continuously improve the sales process.

## Objective
The objective of this project is to transform raw, inconsistent retail sale data into meaningful insights through cleaning and analysis. By addressing duplicates, missing values, and formatting errors, the dataset will be prepared for reporting and visualization. 

### Exploratory Analysis
The "Vehicle Sales and Market Trends Dataset" provides a comprehensive collection of information pertaining to the sales transactions of various vehicles. This dataset encompasses details such as the year, make, model, trim, body type, transmission type, VIN (Vehicle Identification Number), state of registration, condition rating, odometer reading, exterior and interior colors, seller information, Manheim Market Report (MMR) values, selling prices, and sale dates.

- Year: The manufacturing year of the vehicle.
- Make: The brand or manufacturer of the vehicle.
- Model: The specific model of the vehicle.
- Trim: Additional designation for the vehicle model.
- Body: The body type of the vehicle (e.g., SUV, Sedan).
- Transmission: The type of transmission in the vehicle (e.g., automatic).
- VIN: Vehicle Identification Number, a unique code for each vehicle.
- State: The state where the vehicle is registered.
- Condition: Condition of the vehicle, possibly rated on a scale.
- Odometer: The mileage or distance traveled by the vehicle.
- Color: The color of the vehicle (e.g., white).
- Interior: The interior color of the vehicle (e.g., black).
- Seller: The seller of the vehicle.
- MMR: The Manheim Market Report (MMR) values.
- Selling Price: The selling price of the vehicle.
- Sale Date: The date the vehicle was sold including tay of the week and time.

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
- Optional Fields (Replaced Nulls): For descriptive fields such as Trim, Body, Transmission, Color, Interior, and Condition, nulls were replaced with the placeholder value “Unknown”. This preserved the dataset size while maintaining clarity in reporting
- Non-Critical Fields (Kept as-is): Fields with very low null counts (e.g., Odometer, MMR, Model) were retained with blanks, as their absence did not materially affect analysis.

### Data Transformation

Create a lookup table to pull the correct price into the dataset.
```
=XLOOKUP([@Item], ItemPriceTable[Item], ItemPriceTable[Price])
```

Filling Null Prices with the Dictionary
```
=IF(ISBLANK([@Price]), XLOOKUP([@Item], ItemPriceTable[Item], ItemPriceTable[Price]), [@Price])
```

Filling Null Items Using Reverse Dictionary
```
=IF(ISBLANK([@Item]), XLOOKUP([@Price], PriceItemTable[Price], PriceItemTable[Item]), [@Item])
```

Filling Quantity Null Values Using Median
```
=IF(ISBLANK([@Quantity]), MEDIAN(QuantityColumn), [@Quantity])
```

 Filling Total Spent Null
 
 ```
=IF(ISBLANK([@TotalSpent]), [@Quantity]*[@Price], [@TotalSpent])
```
## Conclusion

### Summary
#### Key Financial Insights
