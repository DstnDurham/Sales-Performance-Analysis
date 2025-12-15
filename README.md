# Sales Performance Analysis
Find the dataset [HERE](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)

## Overview
The Dirty Retail Store Sales dataset contains 12,575 rows of synthetic data representing sales transactions from a retail store. The dataset includes eight product categories with 25 items per category, each having static prices. It is designed to simulate real-world sales data, including intentional "dirtiness" such as missing or inconsistent values. 

## Objective

### Exploratory Analysis
### Data Preprocessing and Cleaning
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
