# FoodHub order analysis

**Where do delivery delays occur, and how much commission do orders generate?** This analysis follows 1,898 FoodHub orders from restaurant preparation through delivery. It examines restaurant demand, cuisine preferences, customer ratings, delivery times, and commission revenue.

The [Python notebook export](FoodHub%20project_vinay.html) contains the analysis and plots. The [order data](foodhub_order.csv) contains one row per order with nine fields, including separate preparation and delivery times in minutes.

## Weekday orders took longer

Across all orders, **200 of 1,898 (10.54%)** took more than an hour from placement to delivery. The table uses the `Weekday` and `Weekend` values in the CSV.

| Day group | Orders | Mean delivery time | Over 60 minutes including preparation |
| --- | ---: | ---: | ---: |
| Weekday | 547 | 28.34 min | 119 (21.76%) |
| Weekend | 1,351 | 22.47 min | 81 (6.00%) |

Weekdays accounted for fewer than a third of orders but **119 of the 200 long waits**. A useful next step is to compare weekday preparation and delivery times by restaurant to see which part of the process contributes most to delays.

## Checking the calculations

- **Delivery time** measures the delivery leg alone. For total wait time, add `food_preparation_time` and `delivery_time`. Question 16 in the export filters for Saturday and Sunday, which leaves its weekend group empty. The table above groups by the actual CSV labels.
- **Ratings** are missing for 736 orders marked `Not given`. Treat these as unrated when comparing restaurants. A missing rating is different from a low score.
- **Commission** depends on the pricing rule. Question 14 asks for 25% on orders above $20, 15% on orders above $5 through $20, and zero otherwise. Applying those rules to the CSV gives **$6,166.30** before any per-order rounding. The saved code applies a flat 15% to every order and reports **$4,697.22**.

The day-group table and tiered commission are recalculated from the CSV. The HTML export preserves the original calculations and outputs.
