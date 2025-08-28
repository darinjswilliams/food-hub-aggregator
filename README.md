# FoodHub demand analysis and customer experience insights
![Foodhub Aggregator](FoodHubSysDiagram.png)

## Overview
FoodHub is a food aggregator app connecting New York’s growing network of restaurants with students and busy professionals via online delivery. The app routes orders directly to restaurants, assigns delivery partners, and captures end-to-end events (confirmations, pickups, drop-offs, ratings). Revenue is generated through a fixed margin per order. This dataset captures operational and customer signals to analyze demand across restaurants and cuisines and enhance customer experience.

---

## Objective
- **Predictive focus:** Understand demand patterns for restaurants and cuisines to inform marketplace balance.
- **Customer experience:** Identify levers impacting ratings and delivery experience to improve satisfaction.
- **Operational efficiency:** Analyze preparation and delivery times to surface bottlenecks and reduce latency.
- **Business strategy:** Translate insights into targeted actions for supply curation, promotions, and logistics.

---

## Data description
- **Scope:** Order-level data from registered customers captured via the FoodHub app.
- **Use cases:** Demand profiling, quality and timeliness analysis, CX optimization, and marketplace strategy.
- **Granularity:** Includes identifiers, order attributes, time-based performance, and post-order ratings.

---

## Data dictionary

| Field                   | Description |
|-------------------------|-------------|
| `order_id`              | Unique ID of the order |
| `customer_id`           | ID of the customer who placed the order |
| `restaurant_name`       | Name of the restaurant |
| `cuisine_type`          | Cuisine category of the order |
| `cost_of_the_order`     | Total order cost |
| `day_of_the_week`       | Weekday or weekend indicator |
| `rating`                | Customer rating out of 5 |
| `food_preparation_time` | Minutes from restaurant confirmation to pickup confirmation |
| `delivery_time`         | Minutes from pickup confirmation to drop-off confirmation |

---

## Approach and methodology
- **Data audit:** Validate schema, handle missing values/outliers, and standardize categories (restaurants, cuisines, day types).
- **EDA and profiling:** Explore demand volume, AOV, and rating distributions by restaurant, cuisine, and day segment.
- **Time analysis:** Correlate prep and delivery times with ratings; identify peak-hour bottlenecks and weekend effects.
- **Customer lens:** Examine repeat behavior proxies (by customer_id) and sensitivity to price vs. time.
- **Actionable segmentation:** Create demand tiers for restaurants/cuisines and time-based service-level segments.
- **Insight delivery:** Convert findings into recommendations for supply curation, promotions, SLAs, and routing.

---

## Key questions to answer
- **Which restaurants lead demand, and when?** Identify top restaurants by orders/AOV and their peak windows.
- **Which cuisines are rising or declining?** Track cuisine mix and momentum across weekdays vs. weekends.
- **What drives ratings most—price or time?** Quantify the impact of prep and delivery time on satisfaction.
- **Where are operational bottlenecks?** Surface restaurants/routes with consistently high delivery latency.
- **How should we target improvements?** Recommend promotions, capacity adjustments, or SLA targets by segment.

---

## Expected outcomes
- **Demand insights:** Clear ranking of high-velocity restaurants and high-growth cuisines by time segment.
- **CX levers:** Quantified effects of preparation and delivery times on ratings with target thresholds.
- **Operational gains:** Identified bottlenecks and recommended SLA adjustments to reduce delivery time variance.
- **Business actions:** Playbook for promotions, supply curation, and logistics optimization tied to measurable KPIs.