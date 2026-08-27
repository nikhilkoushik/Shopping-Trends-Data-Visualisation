# Shopping Trends & Customer Behavior Analytics | Tableau

An interactive Tableau analytics project that examines customer purchase patterns, subscription behavior, discount effectiveness, product-category satisfaction, and location-level shipping preferences. The workbook translates 3,900 retail transactions into business-facing dashboards and recommendations for customer segmentation, promotion strategy, and localized fulfillment.

## Business Objective

Retail teams need to understand which customer groups drive spend, whether discounts and promotional codes improve order value, and how shipping and payment preferences vary by market. This project answers those questions through interactive Tableau dashboards and a guided story.

## Dataset

| Metric                |                                      Value |
| --------------------- | -----------------------------------------: |
| Customer transactions |                                      3,900 |
| Unique customers      |                                      3,900 |
| Data fields           |                                         18 |
| Duplicate records     |                                          0 |
| Product categories    | Clothing, Accessories, Footwear, Outerwear |

Key fields include customer demographics, purchase amount, category, location, season, review rating, subscription status, shipping type, discount and promo-code use, prior purchases, payment method, and purchasing frequency.

## Dashboards and Analysis Areas

| Dashboard / Story                  | Business Question Answered                                                                           | Analysis Included                                                                                                                   |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Purchase Patterns                  | Which customer segments spend the most and how do they differ?                                       | Average purchase amount by age group and gender, subscription behavior, review ratings by category, category/season treemap         |
| Purchase Distribution              | What purchase ranges, categories, and frequencies drive demand?                                      | Purchase-amount histogram, frequency distribution, segment revenue ranking                                                          |
| Promotion & Discount Effectiveness | Do discounts and promo codes increase average order value or volume?                                 | Average order value and customer count by category, discount status, and promo-code usage                                           |
| Location, Shipping & Payment       | Which markets have the most customers and what fulfillment choices influence spend and satisfaction? | Customer counts by location, shipping distribution, shipping/purchase heatmaps, shipping/review heatmaps, payment/purchase heatmaps |

## Tableau Calculations and Data Preparation

* Created age bands: **18–25**, **26–35**, **36–50**, and **51+**.
* Built a customer segment field combining **age group, gender, and subscription status**.
* Created binary indicators for subscribers, discount use, and promo-code use.
* Created purchase-amount bins and price tiers for distribution analysis.
* Used interactive filters and dashboard actions to explore category, age, gender, subscription, location, discount, shipping, and payment patterns.

## Key Findings

### Customer Segments and Product Experience

* **Females aged 26–35** have the highest average order value at approximately **$62**.
* **Males aged 36–50** have the lowest average order value at approximately **$58**.
* Subscribers average **26 prior purchases**, compared with **25** for non-subscribers.
* **Footwear** is the highest-rated product category at **3.79 stars** on average.
* Within Footwear, Spring products average **3.82 stars**; Summer Clothing averages **3.69 stars**, indicating a potential seasonal product-quality or fit issue.

### Purchase Distribution and Revenue Concentration

* More than **50% of orders** fall in the **$20–$50** purchase range.
* Clothing is the leading category in this mid-ticket range, followed by Footwear and Outerwear.
* Monthly buyers represent the largest share of orders in the $20–$50 range, followed by fortnightly and weekly buyers.
* **51+ male non-subscribers** generate the largest total segment revenue at approximately **$38K**, followed by **51+ female non-subscribers** at approximately **$30K**.

### Discounts and Promo-Code Performance

* For non-discounted orders, Accessories and Clothing average approximately **$60–$61** per order; Outerwear averages **$58.66**.
* Discounts increase average order value only for Footwear, from **$59.08** to **$61.80**.
* Average order value declines after discounting for the other categories; for example, Accessories fall from **$60.89** to **$58.49**.
* Every category has fewer discounted than non-discounted orders. Promo-code analysis shows the same overall pattern.

### Location, Shipping, and Payment Insights

* Among the top ten locations by customer count, **Montana (96)** and **California (95)** lead.
* Free Shipping is the most-used shipping option in Montana (**22 orders**) and New York (**20 orders**).
* California has the highest Standard Shipping average order value at **$67.31**.
* Nebraska has the highest Next Day Air average order value at **$68.92**.
* Montana’s Standard Shipping has the strongest average review rating (**4.035**), while Illinois has the lowest Standard Shipping rating (**3.333**).
* Store Pickup in Montana produces an average order value of **$73.52**; Debit Card purchases in Idaho average **$71.86**.

## Business Recommendations

1. Target high-value **26–35 female** customers with loyalty and cross-sell campaigns, while protecting the larger total-revenue contribution from **51+ non-subscribers**.
2. Use discounts selectively. Footwear is the only category where discounts lift average order value; test non-price promotions for other categories.
3. Investigate Summer Clothing feedback, where lower ratings may indicate seasonal quality, product-fit, or assortment problems.
4. Localize shipping and payment offers. Promote Store Pickup in Montana, optimize Standard Shipping offers in California, and investigate lower customer satisfaction for Illinois Standard Shipping.
5. Use purchasing-frequency segments to tailor mid-ticket campaigns, particularly toward monthly buyers who account for the largest share of $20–$50 purchases.

## Repository Structure

```text
.
├── Shopping_trends_final_Project.twbx
├── shopping_trends_updated.csv
└── README.md
```

## Tools

* Tableau Desktop
* Tableau Stories and interactive dashboards
* Calculated fields and bins
* Data cleaning and segmentation
* Exploratory data analysis
* Retail customer and marketing analytics

## How to View the Project

1. Download `Shopping_trends_final_Project.twbx`.
2. Open it in Tableau Desktop or Tableau Public.
3. Navigate through the story points to explore purchase patterns, discount impact, and location-level fulfillment insights.
4. Use the dashboard filters to analyze customer behavior by category, age group, gender, subscription status, and geography.
