# Superstore Sales Analysis

## About the Project
This project analyzes sales data of a superstore to understand which regions, categories, and products drive the most sales, and how delivery performance varies by shipping mode. The dataset contains 9,800 orders with details such as order date, ship date, city, region, category, sub-category, product name, customer segment, and sales.

## Charts

<img src="region_sales.png" width="600">
<img src="monthly_trend.png" width="600">
![Sales by Region](region_sales.png)
![Sales by Category](category_sales.png)


## Tools Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Data Cleaning
- Loaded the CSV with `latin1` encoding to fix a UnicodeDecodeError caused by special characters in product names.
- Converted Order_Date and Ship_Date from text to datetime using `dayfirst=True`, as dates were in day/month/year format.
- Filled 11 missing Postal_Code values with 0 and converted the column back to integer (missing values had forced it to float).
- Checked for duplicate rows — none found.

## Questions Answered
- Which region has the highest sales?
- Which category and sub-category have the highest sales?
- What is the monthly sales trend?
- What are the top 10 products by sales?
- Which customer segment has the highest sales?
- What are the top 10 cities by sales?
- Which ship mode is used the most?
- How many days does delivery take on average?
- Which sub-category leads within each category?

## Key Findings
- The **West** region generates the highest sales.
- **Technology** is the top category, and **Phones** is the top sub-category.
- **Phones** (Technology) and **Chairs** (Furniture) both cross 300,000 in sales, well ahead of every other sub-category.
- The best-selling product is the **Canon imageCLASS 2200 Advanced Copier**.
- The **Consumer** segment contributes the most sales.
- Sales peaked in **July 2018**.
- **Standard Class** is the most used ship mode (about 60% of orders), and it is also the slowest — about 5 days on average. Overall average delivery time is about 4 days, while Same Day orders arrive the same day.

## Recommendaions
- Focus marketing on the West region and Technology category, which drive the most sales.
- Promote Phones and Chairs, the two strongest sub-categories.
- Encourage faster shipping options, since most orders use the slowest Standerd Class delivery.
