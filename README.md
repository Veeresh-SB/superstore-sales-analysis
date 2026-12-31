# Superstore Sales & Profit Analysis

Which products, regions and discount levels cost a retailer profit? This exploratory analysis covers 9,994 US retail order lines using Python.

**Tools:** Python, Pandas, Matplotlib, Jupyter Notebook

**[Open the notebook](superstore_sales_analysis.ipynb)**

## Key findings

- **Discounts of 30% or more lose money.** Average profit falls from 66.90 with no discount to −45.68 at 30% and −310.70 at 50%.
- **Tables are the biggest loss-maker:** 206,966 in sales but −17,725 in profit. Bookcases and Supplies also lose money.
- **Furniture sells well but earns little:** 742,000 in sales for 18,451 in profit, a margin of about 2.5%.
- **Technology and the West region lead**, with profits of 145,455 and 108,418.

![Line chart of average profit by discount level: negative from 30% upward](images/superstore-discount-profit.png)

![Bar chart of total profit by sub-category: Copiers highest, Tables the biggest loss](images/superstore-subcategory-profit.png)

## Recommendations

- Review discounts of 30% or more before approving them.
- Check pricing and discounts on Tables and Bookcases first.

## Method

1. Checked data types and missing values (none found).
2. Reviewed summary statistics and correlations between sales, profit, discount and quantity.
3. Compared sales and profit by category, region and sub-category.
4. Compared average profit at each discount level.

Some discount levels have few orders (11 at 45%, 66 at 50%), so those averages are less certain. The analysis shows a link between discounts and losses, not proof that discounts alone cause them.

## Run it

1. Download the Sample Superstore dataset from Kaggle and save it here as `SampleSuperstore.csv`.
2. Run `pip install -r requirements.txt`.
3. Open the notebook in Jupyter and run all cells.
