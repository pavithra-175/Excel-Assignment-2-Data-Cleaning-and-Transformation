# Excel-Assignment-2-Data-Cleaning-and-Transformation

Project Overview

This assignment focuses on cleaning, transforming, and formatting product data using Microsoft Excel. Various Excel functions and tools were used to improve data quality and prepare the dataset for analysis.

Steps Performed

1. Handling Missing Values

- Used "Ctrl + G → Special → Blanks" to identify missing values.
- Applied Median Imputation using "IF" and "ISBLANK" functions in the Price column.
- Used nested "IF" conditions with "ISBLANK" to fill missing Category values based on Product Name.

2. Correcting Inconsistent Data

- Identified inconsistent capitalization in Product Name and corrected it using Find and Replace ("Ctrl + H").
- Identified spelling mistakes in Category and replaced "Electroni" with "Electronics".

3. Removing Duplicates

- Selected the dataset and used Data → Remove Duplicates to remove duplicate records.

4. Splitting Data and Merging Data

- Used Data → Text to Columns to split Product ID into separate columns.
- Used the "CONCATENATE" function to combine Product Name and Brand Name.

5. Number Formatting

- Applied Dollar Currency ($) using Home → Number → Currency.
- Changed the Manufacturing Date display using Home → Number Format → Date.

6. Conditional Formatting

- Applied Home → Conditional Formatting → Data Bars to visualize Price values.
- Used New Rule → Use a formula to determine which cells to format to highlight Electronics category rows.

Formula used:

=$F2="Electronics"

Tools and Functions Used

- Microsoft Excel
- IF, ISBLANK, MEDIAN
- CONCATENATE
- Find and Replace
- Remove Duplicates
- Text to Columns
- Conditional Formatting
- Currency and Date Formatting

Conclusion

Successfully performed data cleaning, transformation, and formatting using Excel tools and functions to improve dataset consistency and readability.
