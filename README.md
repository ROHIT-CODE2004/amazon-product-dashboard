# Amazon India Product Pricing & Ratings Dashboard (Excel)

An interactive Excel dashboard analysing pricing, discounts and customer ratings for 1,351 Amazon India products.

![Dashboard preview](images/dashboard.png)

## Questions answered
- How are products spread across price bands and sub-categories?
- How deep are discounts, and do they differ by price band?
- Do bigger discounts go with better ratings?
- Which products have the most ratings?

## Features
- Category drop-down that updates the KPI cards, charts and top 10 table
- 6 KPI cards and 6 native Excel charts
- Formula-driven analysis (COUNTIFS, AVERAGEIFS, SUMIFS, INDEX/MATCH, LARGE), no macros
- Documented data cleaning

## Key findings
- **Catalogue concentration:** Electronics, Home & Kitchen, Computers & Accessories make up 97.2% of products.
- **Discounting is deep:** The average discount is 46.7%, and 45.0% of products are discounted by more than 50%.
- **Ratings are high and tightly grouped:** 74.8% of rated products score 4.0 or higher. The average is 4.09.
- **Discount vs rating:** Correlation is -0.16. Average rating is 4.17 at 0-20% off and 4.07 at 61-80% off.
- **Category discount gap:** Among the four main categories, Computers & Accessories has the highest average discount (53.2%) and Office Products the lowest (12.4%).
- **Customer engagement:** Electronics has the largest share of rating counts (59.7%).
- **Most common price point:** The 201-500 (₹) band has the most products: 341 (25.2%).

## Data cleaning
- **Raw rows loaded:** 1,465
- **Duplicate product IDs removed:** 114 rows. Kept the row with the highest rating count per product.
- **Unique products analysed:** 1,351
- **Prices, discount, rating count:** Removed ₹, comma and % symbols and converted to numbers.
- **Invalid or missing ratings:** 1 left blank and excluded from rating averages.
- **Missing rating counts:** 2 left blank.
- **Categories:** Split the category path into main and sub-category. Small main categories grouped as "Other".
- **Columns dropped:** User IDs, user names, review text, descriptions and image links (not needed; avoids sharing personal data).
- **Limitation:** The data has no order dates, units sold or revenue, so this is not a sales performance analysis.

## Files
| Path | Description |
|---|---|
| `Amazon_Product_Dashboard.xlsx` | Dashboard, analysis, insights, data and cleaning log |
| `data/amazon_clean.csv` | Cleaned dataset |
| `images/dashboard.png` | Preview image |

## How to use
1. Download and open the workbook in Microsoft Excel (click **Enable Editing** if asked).
2. On the **Dashboard** sheet, choose a category in the orange box.

## Tools
Microsoft Excel workbook, generated with Python (pandas, XlsxWriter).
