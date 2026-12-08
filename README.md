# E-Commerce Sales Analysis Dashboard

An Excel project by Ritik Kumar Koli, built during the Data Analytics internship at Pluto Academy. Dataset: Olist Brazilian E-Commerce (public dataset, 2016 to 2018).

![Dashboard](Dashboard.png)

**Interactive demo:** [Watch the dashboard video](Intrective_Dashboard.mp4) (slicers in action)

## Overview
I wanted to take a multi-table e-commerce dataset, join it into one clean model, and turn it into a dashboard that answers real business questions: what sells, where, when, and how happy customers are.

## Dataset
The Olist data comes as separate files, which I combined using Power Query:
Orders, Order Items, Customers, Products, Sellers, Reviews, Payments, Geolocation and the category name translation table.

## Tools used
- Microsoft Excel
- Power Query (cleaning and merging the tables)
- Pivot Tables (aggregations behind every chart and KPI)
- Charts, KPI cards and slicers (dashboard)

## The dashboard
- **Slicers:** Year, State and Review score. They filter the charts together.
- **KPI cards:** Revenue, Total Orders, AOV (average order value), Top State, Top Category, Top Review.
- **Charts:** Top States (bar), Review score distribution (pie), Monthly Sales Trend (line), AOV Trend (line).

### Headline numbers (all years, all states)
| KPI | Value |
|---|---|
| Revenue | about 14.27 million |
| Total Orders | 119,143 |
| AOV | 120.65 |
| Top State | SP (Sao Paulo) |
| Top Category | health_beauty |
| Most common review | 5 stars |

## Questions answered
1. **Which product category earns the most revenue?** Health & Beauty.
2. **Which month had peak sales?** November 2017.
3. **Which state performs best?** Sao Paulo (SP), well ahead of every other state.
4. **How does average order value behave over time?** It stays fairly stable with small ups and downs.
5. **How do customers rate their orders?** 5 stars is the most common score: about 56% of rated orders (66,343), followed by 4 stars (about 19%) and 1 star (about 13%).

## Key insights
- Health & Beauty is the top revenue category.
- SP is the single biggest state by revenue.
- Over half of the reviews are 5 stars, but about 1 in 8 is 1 star, which is worth looking into.
- Sales grew strongly from 2017 into 2018.
- Credit card is the most used payment method.

## Business recommendations
- Put more marketing behind Health & Beauty products.
- Focus promotions on Sao Paulo, and test the next few states to reduce dependence on one region.
- Keep service quality high to protect the review scores, and study the 1-star reviews for causes.
- Prepare inventory ahead of peak periods such as November.
- Encourage digital payments, since credit card is already the preferred method.

## Limits
- The data is a public dataset from 2016 to 2018, so the findings describe that period, not today's market.
- 2016 has very few orders, so year-on-year comparisons should start from 2017.
- Insights here come from the numbers only. I do not have the seller's side (costs, margins), so profit is not analysed.

## Files
- [Dashboard.png](Dashboard.png) : screenshot of the final dashboard
- [Intrective_Dashboard.mp4](Intrective_Dashboard.mp4) : short video of the slicers working
- [E-commerce_Sales_Analysis.xlsx](E-commerce_Sales_Analysis.xlsx) : full workbook (about 24 MB, download and open in desktop Excel; slicers do not work in the browser preview)

## Author
Ritik Kumar Koli
Data Analytics Intern, Pluto Academy
