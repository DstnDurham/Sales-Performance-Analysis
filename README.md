# Sales Performance Analysis
Find the dataset [HERE](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)

## Overview
Sales analysis is the process of examining transactional data to understand how products, customers, and stores contribute to overall business performance. By analyzing sales records, organizations can identify trends, measure profitability, and uncover opportunities for growth. 

When sales performance analysis is used effectively, it serves as a powerful tool to drive growth, increase revenue, and enhance overall team performance. By consistently measuring and evaluating key performance metrics, sales leaders can identify what works, what doesn’t, and where opportunities for improvement lie; they create a feedback loop that helps continuously improve the sales process.

## Objective
The objective of this project is to transform raw, inconsistent retail sale data into meaningful insights through cleaning and analysis. By addressing duplicates, missing values, and formatting errors, the dataset will be prepared for reporting and visualization. 

### Exploratory Analysis
The Dirty Cafe Sales dataset contains 10,000 rows of synthetic data representing sales transactions in a cafe. This dataset is intentionally "dirty," with missing values, inconsistent data, and errors introduced to provide a realistic scenario for data cleaning and exploratory data analysis (EDA).

- **Transaction ID:** A unique identifier for each transaction.
- **Item:** The name of the purchased item.
- **Quantity:** The quantity of the item purchased.
- **Price Per Unit:** The static price of a single unit of the item.
- **Total Spent:** The total amount spent on the transaction. Calculated as Quantity * Price Per Unit.
- **Payment Method:** The method of payment used. May contain missing or invalid values. (Cash, Credit Card)
- **Location:** The location where the transaction occurred. (In-store, Online)
- **Transaction Date:** The date of the transaction.

### Data Preprocessing and Cleaning

The first step involed structuring the dataset into an Excel table. This makes the dataset easier to filter, manage, and sort.

<img width="266" height="162" alt="image" src="https://github.com/user-attachments/assets/c82eabd6-ccff-4919-830a-dae770363601" />


After applying Excel's duplicate detection, no duplicates were found. 

<img width="243" height="145" alt="image" src="https://github.com/user-attachments/assets/feb5750c-16ec-4700-9c32-f6e88f5c22c8" />

A NULL count was calculated across the dataset and for each column. Items, Quantity, Price Per Unit, Total Spent, Payment Method, Location, and Transaction Date contained a total of 6,826 null values. 

<img width="193" height="417" alt="image" src="https://github.com/user-attachments/assets/707338dc-1223-402a-b018-6462f4ddc87a" />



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
