## Table of Contents

1. [Pricing Fields](#pricing-fields)  
1. [Discounted Prices](#discounted-prices)  
1. [Date-Based Price Rates](#date-based-price-rates)  
    1. [How to Set](#how-to-set)  
    1. [Behavior](#behavior)  
1. [Price Change Rate](#price-change-rate)  
1. [Calculation Algorithm](#calculation-algorithm)  
    1. [Date-Based Price Rates Calculation](#date-based-price-rates-calculation)  
    1. [Default Pricing Calculation](#default-pricing-calculation)  
        1. [Basic Rules](#basic-rules)  
        1. [Examples](#examples)  
            1. [Example 1: 10 Hours](#example-1-rental-for-10-hours)  
            1. [Example 2: 36 Hours](#example-2-rental-for-36-hours-1-day-and-12-hours)  
            1. [Example 3: 10 Days](#example-3-rental-for-10-days)  
            1. [Example 4: 42 Days](#example-4-rental-for-42-days)  
    1. [Function Reference](#function-reference)  


## Pricing Fields

Each car in BookCars supports a set of flexible pricing fields to accommodate different rental durations and discount strategies.

| Field                         | Duration       | Required | Description                                      |
|------------------------------|----------------|----------|--------------------------------------------------|
| **Daily Price**              | 1 day          | ✅ Yes   | Base daily rental price                          |
| **Discounted Daily Price**   | 1 day          | ❌ No    | Reduced daily rate                               |
| **Hourly Price**             | 1 hour         | ❌ No    | Base price for hourly rentals                    |
| **Discounted Hourly Price**  | 1 hour         | ❌ No    | Reduced hourly rate                              |
| **Bi-Weekly Price**          | 3 days         | ❌ No    | Price for a 3-day rental block                   |
| **Discounted Bi-Weekly Price**| 3 days        | ❌ No    | Reduced price for a 3-day rental block           |
| **Weekly Price**             | 7 days         | ❌ No    | Price for a 7-day rental                         |
| **Discounted Weekly Price**  | 7 days         | ❌ No    | Reduced weekly price                             |
| **Monthly Price**            | 30 days        | ❌ No    | Price for a 30-day rental                        |
| **Discounted Monthly Price** | 30 days        | ❌ No    | Reduced monthly price                            |
| **Date-Based Price Rates**   | Custom dates   | ❌ No    | Overrides daily pricing for specific date ranges |

**Only Daily Price is required.** All other pricing fields are optional.

## Discounted Prices

For each pricing tier (hourly, daily, bi-weekly, weekly, monthly), a **discounted price** can be set.

- If a **discounted price is provided**, it will **override the regular price** during price calculation.
- The discounted price must be the **final amount** (i.e., already reduced).
- Example:  
  If `WeeklyPrice = $200` and you want to give a $20 discount, then  
  `DiscountedWeeklyPrice = $180`

**Important**: Do **not** set the discounted price as the discount amount. Always use the total **after** discount.  
Incorrect values will result in inaccurate pricing.

## Date Based Price Rates

BookCars allows defining **custom daily prices** for specific date ranges (e.g. holidays, peak seasons).

### How to set:

1. Go to **Create Car** or **Update Car** page in the **Admin Panel**.
2. Enable the toggle: **Date-Based Price**
3. Add entries with:
   - `startDate`
   - `endDate`
   - `dailyPrice`

To define a rate for a single day (e.g. `02/16/2025`), set `startDate` and `endDate` to the same value.

### Behavior:

- Date-based rates are used **in place of daily price** during price calculation.
- If no match is found for a date, the system falls back to the default **Daily Price** or **Discounted Daily Price**.

## Price Change Rate

You can set a **price change rate (+/- %)** from the **Create Supplier** and **Update Supplier** pages in the admin dashboard. This rate is applied to calculate the total rental price, and it can be either **positive** (markup) or **negative** (discount). Only admins can edit this field.

If the **price change rate** is **positive**, the total price increases.

If the **price change rate** is **negative**, the total price decreases.

For example if the price change rate is equal to `10%` and the rental price is `$100`, the total price will be: `$100 + $100 * 10% = $110`

And if the price change rate is equal to `-10%` and the rental price is `$100`, the total price will be: `$100 - $100 * 10% = $90`

This feature allows flexible pricing adjustments based on supplier preferences.

## Calculation Algorithm

BookCars supports two modes of pricing calculation:

### Date-Based Price Rates Calculation

If the **Date-based price rates** option is enabled, pricing is calculated **per day** based on the configured date-specific rates.

#### How it works:

1. The calculation starts at the **booking start date**.
2. For each day in the rental period:
   - The system checks if the current date falls within any defined **price rate range** (`startDate` to `endDate`).
   - If a match is found, the corresponding **custom price rate** is applied.
   - If no match is found, the system falls back to the car’s **daily** or **discounted daily** price.
3. The matched price is added to the total.
4. The loop continues until the **booking end date** is reached.

### Default Pricing Calculation

If date-based pricing is disabled, pricing is calculated using the car’s predefined pricing tiers.

#### Basic Rules

- **If no pricing tiers are set:**  
  `Price = TotalDays × DailyPrice`

- **If hourly price is set and rental duration is less than one day:**  
  `Price = TotalHours × HourlyPrice`

- **If hourly price is set and rental duration is more than one day:**  
  `Price = (FullDays × DailyPrice) + (RemainingHours × HourlyPrice)`

- **If hourly price is not set and rental is less than one day:**  
  `Price = 1 × DailyPrice`

- **If weekly / bi-weekly / monthly prices are set:**  
  The system uses a **Dynamic Programming algorithm** to evaluate all possible combinations of configured rates (`MonthlyPrice`, `WeeklyPrice`, `BiWeeklyPrice`, `DailyPrice`) and selects the **absolute lowest total cost**.

> [!NOTE]
> Tier prices do not need to be strictly proportional or monotonic. If combining multiple shorter packages (e.g., two 3-day bi-weekly blocks) is cheaper than a single longer package (e.g., a 7-day weekly rate), the algorithm automatically chooses the cheaper combination.

### Examples

#### Example 1: Rental for 10 Hours

1. If **HourlyPrice** is set:  
   `Price = 10 × HourlyPrice`

2. If **HourlyPrice** is not set:  
   `Price = 1 × DailyPrice`

#### Example 2: Rental for 36 Hours (1 day and 12 hours)

1. If **HourlyPrice** is set:  
   `Price = 1 × DailyPrice + 12 × HourlyPrice`

2. If **HourlyPrice** is not set:  
   `Price = 2 × DailyPrice`

#### Example 3: Rental for 10 Days

1. If **Weekly ($500)** and **Bi-Weekly ($200)** prices are set:  
   `Price = 1 × WeeklyPrice ($500) + 1 × BiWeeklyPrice ($200) = $700`

2. If **Bi-Weekly ($100)** is configured significantly lower than **Weekly ($1000)**:  
   `Price = 3 × BiWeeklyPrice ($300) + 1 × DailyPrice ($100) = $400`  
   *(The algorithm automatically favors three 3-day blocks + 1 day over the expensive weekly rate).*

3. If no pricing tiers are set:  
   `Price = 10 × DailyPrice`

#### Example 4: Rental for 42 Days

1. If **Monthly**, **Weekly**, and **Bi-Weekly** prices are set:  
   `Price = 1 × MonthlyPrice + 1 × WeeklyPrice + 1 × BiWeeklyPrice + 2 × DailyPrice`

2. If **Monthly** and **Weekly** prices are set:  
   `Price = 1 × MonthlyPrice + 1 × WeeklyPrice + 5 × DailyPrice`

3. If **Monthly** and **Bi-Weekly** prices are set:  
   `Price = 1 × MonthlyPrice + 4 × BiWeeklyPrice`

4. If only **Monthly** price is set:  
   `Price = 1 × MonthlyPrice + 12 × DailyPrice`

5. If no pricing tiers are set:  
   `Price = 42 × DailyPrice`

### Function Reference

This pricing logic is implemented in the following function: [`calculateTotalPrice`](https://github.com/aelassas/bookcars/blob/main/packages/bookcars-helper/index.ts)

This function is used by **the backend, frontend, and mobile app** to ensure consistent and accurate pricing across all platforms.

It dynamically applies the appropriate price tiers based on:
- Rental duration (in days and hours)
- Available pricing fields (hourly, daily, bi-weekly, weekly, monthly)
- Optional date-based overrides
