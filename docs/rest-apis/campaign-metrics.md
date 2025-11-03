# Campaign Metrics

The **Campaign Metrics Module** provides analytics and performance measurement for advertising campaigns. It exposes calculated KPI values and supports trend-based analysis to evaluate campaign effectiveness across channels, audiences, and time windows.

## Key Performance Indicators (KPIs)

The system tracks and calculates the following KPIs from campaign metrics data:

1. **Impressions**: Total number of campaign views/ad displays
2. **Clicks**: Total number of clicks on campaign advertisements
3. **Spend**: Total amount spent on the campaign
4. **Revenue**: Total revenue generated from attributed sales
5. **CTR (Click-Through Rate)**: Percentage of impressions that resulted in clicks
6. **CPC (Cost Per Click)**: Average cost for each click
7. **ROAS (Return on Ad Spend)**: Revenue generated per unit of spend
8. **ACOS (Advertising Cost of Sales)**: Percentage of sales revenue spent on advertising
9. **Frequency**: Average number of times a user saw the campaign
10. **Conversions**: Number of attributed purchase events (distinct orders)
11. **Conversion Rate**: Percentage of clicks that resulted in conversions
12. **Units Sold**: Total quantity of products sold from attributed orders
13. **Reach**: Number of unique users who saw the campaign (from impressions)
14. **Click-Based Attribution Sales**: Sales attributed to click interactions
15. **View-Based Attribution Sales**: Sales attributed to view interactions (no click)
16. **New-to-Brand Customers**: Number of customers purchasing the brand for the first time
17. **New-to-Brand Sales**: Revenue from new-to-brand customers
18. **Attributed Sales 1d**: Sales attributed within 1-day attribution window
19. **Attributed Sales 7d**: Sales attributed within 7-day attribution window
20. **Attributed Sales 14d**: Sales attributed within 14-day attribution window
21. **Add-to-Cart Rate**: Percentage of clicks that resulted in add-to-cart events

## KPI Trends

Trends provide time-series analysis of KPIs, showing how metrics change over time with daily granularity. Each trend includes:

* **Data Points**: Daily values for the selected KPI
* **Average Value**: Mean value across the date range
* **Peak Value**: Maximum value in the date range
* **Peak Date**: Date when the peak value occurred

## Endpoints

| Method | Endpoint                                          | Description                                            |
| ------ | ------------------------------------------------- | ------------------------------------------------------ |
| `GET`  | `/v2/ecommerce/campaign-metrics/analytics/kpi`    | Get aggregated KPI metrics (Admin authenticated)       |
|        |                                                   |                                                        |
| `GET`  | `/v2/ecommerce/campaign-metrics/analytics/trends` | Get KPI trends for chart display (Admin authenticated) |

***

## Authentication Headers

| Parameter                 | Description                                                                    | Type                  |
| ------------------------- | ------------------------------------------------------------------------------ | --------------------- |
| `gamix-app-id`            | Unique identifier of the APP.                                                  | Authentication header |
| `x-coretava-access-token` | Coretava service account token. **Must be used together with `gamix-app-id`**. | Authentication header |
