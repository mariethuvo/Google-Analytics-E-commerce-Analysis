# Google-Analytics-E-commerce-Analysis

## 📌 Project Overview

* This project uses SQL in Google BigQuery to analyze the Google Analytics public e-commerce dataset.
* The goal is to answer real business questions related to traffic performance, user behavior, conversion efficiency, and revenue contribution across time, traffic sources, devices, and products.
* All analysis was performed directly in Google BigQuery, focusing on query optimization, analytical SQL, and business interpretation.

## 🎯 Business Objectives

* Evaluate website traffic and engagement trends

* Measure conversion and bounce rates by traffic source

* Understand revenue drivers across channels and devices

* Analyze user purchase behavior

* Identify product-level cross-sell opportunities

* Build conversion funnels and cohort-style analysis

🗂 Dataset

* Table Schema: https://support.google.com/analytics/answer/3437719?hl=en

* Type: Web analytics & e-commerce transaction data

* Timeframe analyzed: 2017


## 🧠 Key Business Questions & SQL Analysis
1️⃣ Traffic & Engagement Overview

Query 01

Calculated total visits, pageviews, and transactions for Jan–Mar 2017

Identified monthly traffic and transaction trends

```
select
 format_date('%Y%m', parse_date('%Y%m%d', date)) as month
 ,sum(totals.visits) visits
 ,sum(totals.pageviews) pageviews
 ,sum(totals.transactions) transactions
from `bigquery-public-data.google_analytics_sample.ga_sessions_2017*`
where _table_suffix between '0101' and '0331'
group by month
order by month asc;
```

2️⃣ Traffic Quality Analysis

Query 02

Calculated bounce rate per traffic source in July 2017

Ranked sources by total visits to assess traffic quality vs volume

```
select
 trafficSource.source
 , count(totals.visits) total_visits
 , count(totals.bounces) as total_no_of_bounces
 ,100*count(totals.bounces) /count(totals.visits) bounce_rate
from `bigquery-public-data.google_analytics_sample.ga_sessions_201707*`
group by trafficSource.source
order by total_visits desc;
```

3️⃣ Revenue Performance by Channel

Query 03

Analyzed weekly and monthly revenue by traffic source in June 2017

Identified channels contributing most to revenue growth

```
select --calculate revenue by month
 'Month' as time_type
 ,format_date('%Y%m', parse_date('%Y%m%d', date)) time
 ,trafficsource.source traffic_source
 ,sum(product.productRevenue)/1000000 revenue
from
 `bigquery-public-data.google_analytics_sample.ga_sessions_201706*`,
 unnest(hits) hits,
 unnest (hits.product) product
where product.productRevenue is not null
group by time_type, time, traffic_source


union all


select --calculate revenue by week
 'Week' as time_type
 ,format_date('%Y%W', parse_date('%Y%m%d', date)) time
 ,trafficsource.source traffic_source
 ,sum(product.productRevenue)/1000000 revenue
from
 `bigquery-public-data.google_analytics_sample.ga_sessions_201706*`,
 unnest(hits) hits,
 unnest (hits.product) product
where product.productRevenue is not null
group by time_type, time, traffic_source

order by revenue DESC;
```


4️⃣ Conversion Efficiency

Query 04

Calculated conversion rate by traffic source for 2017

Ranked channels by conversion effectiveness

```
with purchaser AS (--calculate avg_pageviews of purchaser 
   select
     format_date("%Y%m", parse_date("%Y%m%d", date)) month,
     sum(totals.pageviews) / count(distinct fullVisitorId) avg_pageviews_purchase
   from
     `bigquery-public-data.google_analytics_sample.ga_sessions_2017*`,
     unnest(hits) hits,
     unnest(hits.product) product
   where
     _TABLE_SUFFIX between '0601' and '0731'
     and totals.transactions >= 1
     and product.productRevenue is not null
   group by month
 ),
 non_purchaser as ( --calculate avg_pageviews of non-purchaser
   select
     format_date("%Y%m", parse_date("%Y%m%d", date)) month,
     sum(totals.pageviews) / count(distinct fullVisitorId) avg_pageviews_non_purchase
   from
     `bigquery-public-data.google_analytics_sample.ga_sessions_2017*`,
     unnest(hits) hits,
     unnest(hits.product) product
   where
     _TABLE_SUFFIX between '0601' and '0731'
     and totals.transactions is null
     and product.productRevenue is null
   group by month
 )


select
 p.month,
 p.avg_pageviews_purchase,
 n.avg_pageviews_non_purchase
from
 purchaser p
join --join 2 CTE using month
 non_purchaser n
using (month)
order by month;
```

5️⃣ User Behavior: Purchasers vs Non-Purchasers

Query 05

Compared average pageviews between purchasers and non-purchasers

Analyzed behavior differences in June & July 2017

```
select
 format_date("%Y%m", parse_date("%Y%m%d", date))  month,
 sum(totals.transactions) / count(distinct fullVisitorId)  avg_transactions_per_user
from
 `bigquery-public-data.google_analytics_sample.ga_sessions_2017*`,
 unnest(hits) hits,
 unnest(hits.product) product
where
 _table_suffix between '0701' and '0731'
 and totals.transactions >= 1
 and product.productRevenue is not null
group by month;
```

6️⃣ Purchase Intensity

Query 06

Calculated average number of transactions per purchasing user in July 2017

Assessed repeat purchase behavior

```
select
 format_date("%Y%m", parse_date("%Y%m%d", date))  month,
 sum(product.productRevenue)/1000000 / sum(totals.visits)  avg_revenue_by_user_per_visit
from
 `bigquery-public-data.google_analytics_sample.ga_sessions_2017*`,
 unnest(hits) hits,
 unnest(hits.product) product
where
 _table_suffix between '0701' and '0731'
 and totals.transactions is not null
 and product.productRevenue is not null
group by month;
```

7️⃣ Device Contribution Analysis

Query 07

Measured revenue contribution by device type (desktop, mobile, tablet)

Ranked devices by revenue ratio

```
with
 henley_buys as ( --select fullvisitorid that bought Youtube men's vintage henley
   select distinct
     fullvisitorid
   from
     `bigquery-public-data.google_analytics_sample.ga_sessions_201707*`,
     unnest (hits) hits,
     unnest (hits.product) product
   where
     product.v2ProductName="YouTube Men's Vintage Henley"
     and product.productrevenue is not null
     and totals.transactions >=1)


 ,other_products as ( --select other products and calculate quantities
   select
     product.v2productname other_purchase_products
     ,sum(product.productquantity) quantity
   from
     `bigquery-public-data.google_analytics_sample.ga_sessions_201707*`,
     unnest (hits) hits,
     unnest (hits.product) product
   where
     product.v2ProductName <>"YouTube Men's Vintage Henley"
     and product.productrevenue is not null
     and totals.transactions >=1
     and fullvisitorid in --filters fullvisitorid that bought Vintage henley CTE above
       (select fullvisitorid
       from henley_buys)
   group by other_purchase_products
   order by quantity desc)


select *
from other_products;
```

8️⃣ Product Cross-Sell Analysis

Query 08

Identified other products purchased by customers who bought
“YouTube Men's Vintage Henley” in July 2017

Output included product name and purchase quantity

```
with raw_data as ( --filter product view, add to cart, purchase
 select
   format_date('%Y%m', parse_date('%Y%m%d', date)) month,
   hits.eCommerceAction.action_type action_type,
   product.productRevenue product_revenue
 from
   `bigquery-public-data.google_analytics_sample.ga_sessions_2017*`,
   unnest(hits) hits,
   unnest(hits.product) product
 where
   _TABLE_SUFFIX between '0101' and '0331'
   and hits.eCommerceAction.action_type in ('2', '3', '6')
),

calculated_field as (
 select
   month,
   countif(action_type = '2')  num_product_view,
   countif(action_type = '3')  num_addtocart,
   countif(action_type = '6' and product_revenue is not null) num_purchase
 from raw_data
 group by month)

select
 month,
 num_product_view,
 num_addtocart,
 num_purchase,
 round(100*num_addtocart/ num_product_view,2) add_to_cart_rate,--calculate add_to_cart rate
 round(100*num_purchase/ num_product_view,2) purchase_rate --calculate purchase_rate
from calculated_field
order by month;
```

## 🛠 Tools & Technologies

* Google BigQuery

* SQL (CTEs, aggregation, window functions)

* Google Analytics public dataset

* Analytical & business-focused querying
