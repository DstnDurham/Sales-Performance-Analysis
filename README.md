# Sales Performance Analysis
Find the dataset [HERE](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)

Find the Excel Workbook [Here](https://1drv.ms/f/c/e01343a8a57ff25d/IgCwKch7VbsoSrtBXTIiWInwAWcpt4UBql7FdpvEvvKoieo?e=OUqwZ6)

<img width="1868" height="1163" alt="Screenshot 2026-12-05 at 09-00-42 Vehicle Financial Analysis dashboard pdf" src="https://github.com/user-attachments/assets/cd3b5d2e-8bd0-4cd0-adc8-12678f97fe89" />


## Overview
Sales analysis is the process of examining transactional data to understand how products, customers, and stores contribute to overall business performance. By analyzing sales records, organizations can identify trends, measure profitability, and uncover opportunities for growth. 

When used effectively, sales performance analysis supports informed business decisions by identifying revenue drivers, customer preferences, and market trends. Measuring and evaluating key performance indicators helps organizations understand what is working, where opportunities exist, and how business operations can be improved.

## Objective
The objective of this project is to transform raw, inconsistent automotive sales data into meaningful business insights through data cleaning, standardization, exploratory analysis, and visualization.

Using Excel and Power Query, the project addresses missing values, inconsistent categorical entries, formatting errors, and data quality issues. The cleaned dataset is then used to evaluate vehicle sales performance, revenue distribution, pricing trends, and geographic differences. 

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

The initial dataset contained 558,838 records. Excel and Power Query were used to inspect, clean, and standardize the data.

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

The cleaning process used different approaches depending on the importance and characteristics of each field.

- Critical Fields (Removed Nulls) : Rows with missing values in VIN, Selling Price, and Sale Date were removed. These fields are essential for uniquely identifying transactions and ensuring accurate reporting.
 
- Optional Categorical Fields: Missing values in Trim, Body, and Transmission were replaced with Unknown to preserve records while maintaining consistency.

- Color and Interior: The 749 missing values in each field were replaced with Unknown. A Unicode-related transformation error was also addressed during the cleaning process.

- Non-Critical Fields (Kept as-is): Fields with very low null counts (e.g., Odometer, MMR, Model) were retained with blanks, as their absence did not materially affect analysis.

The cleaning process preserved usable records while distinguishing between missing critical information and missing descriptive attributes.


### Record Corrections and Validation

During validation, an inconsistency was identified in 26 Jetta-related records. Four VIN values had previously been removed because the VIN information was shifted into the State column rather than appearing in the VIN column.

The original source data remained unmodified, allowing the affected records to be investigated and corrected using a separate correction table.

The VIN values were manually reconciled, and the affected records were reviewed against the original source. The issue was treated as a source-data inconsistency rather than a duplicate-record problem.

Previously excluded records without sale dates were also reviewed to ensure the final dataset followed the intended inclusion criteria.

Additional validation included checking record uniqueness and confirming data types.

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
  
| Make | Standardized Name |
|---|---|
| Chev Truck | Chevrolet |
| Chevrolet | Chevrolet |
| Dodge Tk | Dodge |
| Dot | Dodge |
| Ford Tk | Ford |
| Ford Truck | Ford |
| Gmc Truck | GMC |
| Landrover | Land Rover |
| Mercedes | Mercedes-Benz |
| Mercedes-B | Mercedes-Benz |
| Mercedes-Benz | Mercedes-Benz |
| Vw | Volkswagen |
| Volkswagen | Volkswagen |
| Volvo | Volvo |

### Body Standardization

A separate mapping table was created for vehicle body types.

The objective was to consolidate variations into consistent categories for analysis.

| Body | Standardized Name |
|---|---|
| Access Cab | Truck |
| Cab Plus | Truck |
| Cab Plus 4 | Truck |
| Club Cab | Truck |
| Crew Cab | Truck |
| Double Cab | Truck |
| Extended Cab | Truck |
| King Cab | Truck |
| Mega Cab | Truck |
| Quad Cab | Truck |
| Regular Cab | Truck |
| Supercab | Truck |
| Supercrew | Truck |
| Beetle Convertible | Convertible |
| G Convertible | Convertible |
| G Coupe | Coupe |
| G Sedan | Sedan |
| Genesis Coupe | Coupe |
| Hatchback | Hatchback |
| Minivan | Minivan |
| Sedan | Sedan |
| Suv | SUV |
| Transit Van | Van |
| Wagon | Wagon |

The mapping tables allowed inconsistent source values to be consolidated without manually editing individual records.

### Mapping Validation

The mapping process was validated by comparing the original categorical values against the standardized mapping tables.

The final validation confirmed that all 558,821 records were accounted for in the Make and Body mapping processes.

Validation focused on:

    - Confirming that every distinct source value had a corresponding mapping.
    - Identifying unmatched manufacturer and body-style values.
    - Correcting trailing spaces and inconsistent spelling.
    - Confirming that all records received a standardized category.
    - Verifying the final record count.

This ensured that variations in manufacturer and body-type descriptions would not fragment the results of subsequent pivot table analysis.

### Outcome and Final Schema

After applying these transformations in Power Query, the dataset was reloaded into Excel with:

- All critical records intact and complete.  
- Optional fields standardized with placeholders.   
- Date and time split into separate columns for easier grouping, filtering, and chronological analysis.
- Make and Body columns standardized via mapping table, eliminating duplicate brand variations
- A consistent structure ready for reporting and visualization.

| Column        | Transformation Applied                                | Purpose / Notes                          |
|---------------|--------------------------------------------------------|------------------------------------------|
| Year          | No missing values                                      | Used for yearly trend analysis            |
| Make          | Standardized via mapping table (e.g., GMC Truck to GMC) | Ensures consistent brand aggregation      |
| Model         | Nulls replaced with "Unknown"                          | Descriptive, low null count               |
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

## PivotTable Analysis and Key Findings

PivotTables were developed to evaluate revenue distribution, vehicle characteristics, geographic performance, and transaction activity.

**Total Revenue by Standardized Body**
| Body Style | Revenue |
|---|---:|
| Sedan | $2,963,271,701 |
| SUV | $2,300,441,069 |
| Truck | $838,422,680 |
| Minivan | $294,108,051 |
| Coupe | $329,406,315 |
| Hatchback | $262,500,810 |
| Convertible | $197,502,401 |
| Wagon | $163,271,616 |
| Van | $99,255,786 |

Sedans generated the highest revenue, contributing approximately 39.8% of the body-style PivotTable total. SUVs followed at approximately 30.9%.
Together, sedans and SUVs accounted for approximately 70.7% of the revenue represented in this analysis.
Trucks represented another significant category, generating approximately $838 million.

**Key finding**: Sedans and SUVs were the dominant revenue-generating vehicle categories, indicating strong demand for passenger vehicles and sport utility vehicles within the dataset.

**Top 10 Models by Revenue**
| Model | Revenue |
|---|---:|
| F-150 | $270,515,259 |
| Altima | $220,490,358 |
| Escape | $165,642,552 |
| Fusion | $159,587,470 |
| G Sedan | $147,837,706 |
| Explorer | $140,065,219 |
| Camry | $139,851,483 |
| 3 Series | $137,361,280 |
| Edge | $110,433,019 |
| Silverado 1500 | $106,597,196 |

The Ford F-150 generated the highest revenue among individual models, exceeding $270 million.
The Nissan Altima ranked second, generating approximately $220 million. Ford also appeared prominently through the Escape, Fusion, Explorer, and Edge.

**Key finding**: Revenue was concentrated among a relatively small group of high-performing models. The Ford F-150 was the leading individual model, while Ford vehicles appeared frequently among the top revenue contributors.

**Revenue by Month**
| Month | 2014 Revenue | 2015 Revenue | Total Revenue |
|---|---:|---:|---:|
| January | $3,204,525 | $1,850,943,632 | $1,854,148,157 |
| February | $10,500 | $2,185,685,104 | $2,185,695,604 |
| March | — | $612,975,547 | $612,975,547 |
| April | — | $14,623,005 | $14,623,005 |
| May | — | $740,406,282 | $740,406,282 |
| June | — | $1,436,203,275 | $1,436,203,275 |
| July | — | $20,259,414 | $20,259,414 |
| December | $604,176,855 | — | $604,176,855 |

January and February were the strongest revenue-generating months, with February leading at approximately $2.19 billion.
June and May also generated substantial revenue, while April and July recorded considerably lower totals.
The distribution indicates that revenue was concentrated in the first half of the year, particularly January, February, and June.

**Key finding**: Monthly revenue was unevenly distributed, with February representing the strongest month in the available transaction data.

**Average Selling Price by Condition**
| Condition | Average Selling Price |
|---:|---:|
| 1 | $3,925.24 |
| 2 | $5,692.14 |
| 3 | $12,275.29 |
| 4 | $17,724.54 |
| 5 | $24,723.88 |
| 11 | $4,504.48 |
| 15 | $3,913.54 |
| 21 | $7,330.60 |
| 25 | $8,839.98 |
| 30 | — |
| 35 | $13,370.99 |
| 40 | — |
| 41 | $17,333.35 |
| 45 | $20,021.23 |
| 49 | $22,905.85 |

The table above highlights selected condition ratings; the complete PivotTable includes additional ratings.
The average selling price generally increases with higher condition ratings.
Vehicles with higher condition scores tend to command higher selling prices, reflecting the relationship between vehicle condition and market value.
For example, vehicles with a condition rating of 49 averaged $22,905.85, compared with $3,925.24 for vehicles rated 1.

**Key finding**: Vehicle condition is an important factor associated with selling price. Higher-rated vehicles generally achieve higher average transaction values.

**Average Selling Price by State**
| State | Average Selling Price |
|---|---:|
| ON | $17,820.58 |
| TN | $17,009.19 |
| PA | $15,946.15 |
| CO | $15,875.89 |
| NV | $15,080.92 |
| MI | $14,891.67 |
| IL | $14,788.74 |
| CA | $14,466.19 |
| MO | $14,466.95 |
| OH | $14,413.08 |
| FL | $13,892.17 |
| NJ | $13,613.07 |
| TX | $13,206.91 |
| MA | $6,769.83 |
| NM | $6,271.60 |

Ontario (ON) recorded the highest average selling price at $17,820.58, followed by Tennessee (TN) at $17,009.19.
Pennsylvania, Colorado, and Nevada also recorded averages above $15,000.
New Mexico recorded the lowest average among the listed regions at $6,271.60.

**Key finding**: Average selling prices varied considerably by geographic region. The differences may reflect variations in vehicle condition, model composition, inventory mix, and regional market characteristics.

**Revenue by Transmission**
| Transmission | Revenue |
|---|---:|
| Automatic | $6,344,611,996 |
| Manual | $188,135,150 |

Automatic transmission vehicles generated the overwhelming majority of revenue, representing approximately 97.1% of the transmission PivotTable total.
Manual transmission vehicles accounted for approximately 2.9%.

**Key finding**: Automatic vehicles dominated the sales mix, generating substantially more revenue than manual transmission vehicles.

**Sales Revenue by Day of the Week**
| Day | Revenue |
|---|---:|
| Sunday | $2,190,450 |
| Monday | $166,304,095 |
| Tuesday | $2,079,110,432 |
| Wednesday | $2,250,821,913 |
| Thursday | $2,086,632,671 |
| Friday | $883,387,537 |
| Saturday | $41,041 |

Wednesday generated the highest revenue, exceeding $2.25 billion.
Tuesday and Thursday also generated more than $2 billion each.
Combined, Tuesday through Thursday represented approximately 86% of the revenue in this PivotTable.
Weekend activity was minimal, with Sunday and Saturday contributing comparatively little revenue.

**Key finding**: Revenue generation was heavily concentrated between Tuesday and Thursday, suggesting that transaction activity followed a weekday-oriented sales schedule.

### Summary

The project transformed an initially inconsistent dataset containing 558,838 records into a standardized dataset containing 558,821 records.
The cleaning process addressed missing values, inconsistent naming conventions, date formatting, Unicode-related errors, and unusual record-level inconsistencies.
Mapping tables were developed to standardize vehicle manufacturers and body styles, while additional validation ensured that all records were accounted for in the final cleaned dataset.

| KPI | Final Value |
|---|---:|
| Total Records | 558,821 |
| Total Selling Price | $7,606,283,687 |
| Average Selling Price | $13,611.31 |

* Vehicle Categories: Sedans and SUVs were the largest revenue-generating body styles.  
* Top Model: The Ford F-150 generated the highest revenue among individual models.  
* Monthly Performance: February was the strongest revenue-generating month.  
* Vehicle Condition: Higher condition ratings generally corresponded with higher average selling prices.  
* Geographic Performance: Ontario recorded the highest average selling price among the listed regions.  
* Transmission: Automatic vehicles accounted for the vast majority of transmission-related revenue.  
* Transaction Timing: Tuesday through Thursday accounted for approximately 86% of the revenue in the day-of-week analysis. 
