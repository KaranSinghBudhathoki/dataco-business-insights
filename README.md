# DataCo Business Insights: Power BI Report

A 7-page Power BI report on the sales, profit and delivery performance of a global retail supply chain, from Jan 2015 to Jan 2018.

![Executive Summary](executive_summary.png)

## Project at a glance
- **Tools:** Power BI Desktop (Power Query, data model, DAX)
- **Data:** "DataCo Smart Supply Chain for Big Data Analysis" from Kaggle. 180,519 order items, 65,752 orders, 20,652 customers and 118 products
- **Full report (PDF):** [DataCo_Business_Insights_Report.pdf](DataCo_Business_Insights_Report.pdf)
- **Power BI file:** [dataco-business-insights.pbix](dataco-business-insights.pbix). Open it in Power BI Desktop (free, Windows only) to see the data model, relationships and DAX measures.
- **How to read it:** each page has Year, Market and Customer Segment slicers. A clickable Home page links to every section.

## What the report answers
- How do sales, profit and margin perform over time and by market?
- Where do orders lose money, and what explains the losses?
- Which shipping modes deliver late?
- Who are the top customers and products?

## Report pages
| Page | What it shows |
|---|---|
| Home | Navigation to every section |
| About | Data source, definitions, notes and limits |
| Executive Summary | One-page view of sales, profit, margin and delivery |
| Sales & Profit | Gross sales, discounts, net sales and profit by market, category and time |
| Loss-Making Orders | Where orders lose money, and what does not explain it |
| Delivery Performance | Late delivery by shipping mode and market, scheduled vs actual days |
| Customers & Products | Top customers, segments, categories and products |

## Key findings
1. **Margin is steady.** $33.05M net sales and $3.97M profit at a 12.0% margin (11.8% to 12.3% in each full year).
2. **Europe and LATAM lead.** Together they bring in over 57% of net sales ($9.8M and $9.2M). Margins are similar in every market.
3. **Late delivery depends on the shipping mode.** 57.3% of shipped orders arrive late, at about the same rate in every market, segment and year. First Class promises 1 day and always takes 2, so every order is late. Second Class promises 2 days but averages 4.0, the same as Standard Class, so 80% of its orders are late.
4. **Nearly 1 in 5 items loses money.** 18.7% of items have negative profit, at the same rate in every market, segment, shipping mode and discount level. The $3.88M of losses take back about half (49.5%) of the $7.85M profit earned on profitable items.
5. **A few big losses cause most of the damage.** The 3.5% of items that lose more than their whole sale value cause 53% of all losses ($2.06M of $3.88M).
6. **Sales depend on very few products.** Five products bring in 61% of net sales, and the top product alone is about 19%.
7. **Many customers order only once.** 43% of customers have ordered once, while 30% have ordered five or more times.

## Recommendations
- Reset the promised delivery days to match reality (First Class 2 days, Second Class 4 days), or fix fulfilment.
- Investigate the items that lose more than they sell, and check their cost and price data, before changing discounts or shipping.
- Protect stock and supply for the top five products.
- Run a second-order campaign for one-time customers.

## Data notes and limitations
- **Data change in Oct 2017:** until Sep 2017 an order has about 3 items, and from Oct 2017 every order has 1, so sales drop sharply while margin stays similar. Trend charts use Jan 2015 to Sep 2017.
- 2018 contains January only, so it looks small in year views.
- 2,855 canceled or suspected-fraud orders are excluded from delivery measures.
- Customers are only in the US and Puerto Rico, but orders ship to 164 countries, so maps use the order destination.
- The data has no cost of goods, budget or forecast, so there is no gross margin and no targets.
- The data has no reviews or complaints, so late delivery cannot be linked to customer satisfaction.
- The currency is not stated, so values are shown in $.
- This is a published academic dataset, so results may not reflect a real company.
- The Key Insights boxes describe all the data and do not change with the slicers.

## What I learned
The hardest parts for me were writing DAX measures and setting up the relationships between tables, because a small mistake can change every number in the report. I learned to check each measure against a simple calculation, and to test totals before trusting a visual.

## Files
- `DataCo_Business_Insights_Report.pdf`: the 7-page report
- `executive_summary.png`: screenshot of the Executive Summary page
- `dataco-business-insights.pbix`: the Power BI file

## Author
Karan | [LinkedIn](https://www.linkedin.com/in/karansinghbudhathoki/)
