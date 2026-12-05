# Stockouts to Savings: Inventory Optimization for a Gas Station Network

A team project (Python) that explores fuel-level, tank, location and invoice data for a network of gas stations, analyzes how well each station manages its fuel inventory, and proposes a cost-effective inventory policy.

## Questions answered in the notebook

1. **Inventory management:** How well does each station manage its fuel inventory and order quantities? Fuel levels were plotted for every tank over time to find stations with effective practices and tanks at risk of stockouts.
2. **Order-quantity savings:** What are the potential savings from optimizing order quantities to maximize supplier discounts while keeping enough inventory? The notebook gives recommendations by station group, with potential savings per order.
3. **Purchase timing:** What additional savings are possible if purchases were consistently made on the best-priced day in the data?
4. **New tank:** Which station benefits most from an additional tank, after subtracting the estimated cost of the tank?

The inventory policy uses the Economic Order Quantity (EOQ) and a Reorder Point (average daily consumption x lead time + safety stock).

## Key results

- **Purchase timing:** Each invoice was compared with the average price for the same station, fuel type and month. Thursday is the cheapest day on average and Tuesday the most expensive, but the differences are small (under 1%). If every purchase got Thursday's price, the saving would be up to about 80,000 dollars a year. This is a ceiling, since a station cannot always choose its delivery day. Saturday is excluded because it has only 13 invoices.
- **New tank:** A new tank only helps if it moves a station into a higher supplier discount tier, because the station buys the same liters either way. Station 5 benefits most: a new gasoline tank moves it from 2 cents to 4 cents per liter, about 51,000 dollars over five years, or about 23,000 dollars after the 28,000 dollar cost of the tank. Most other stations do not pay back the tank.

## Data preparation

- Combined two fuel-level files (about 1.86 million readings) and merged them with the tank, location and invoice tables.
- Cleaned the merged data, handled missing values and checked for inconsistencies before analysis.

## Data

The datasets (`Fuel_Level_Part_1.csv`, `Fuel_Level_Part_2.csv`, `Tanks.csv`, `Locations.csv`, `Invoices.csv`) were provided for the course project and contain obfuscated industry data, so they are not redistributed in this repository. To run the notebook, place the files in the same folder as the notebook, using the file names read in its first cells.

## Assumptions and limitations

- **Demand is inferred from purchases.** Consumption is estimated from liters invoiced, not from sales.
- **Tank benefit is undiscounted.** The 5-year benefit does not adjust for inflation or the time value of money.
- **New tank size.** The new tank is assumed to match the largest existing tank at the station, and the tank cost is an assumed average.
- **Weekday effect.** The price differences between days are small, and the savings figure assumes the cheapest day's average price is always achievable.

## Looking back: what we would improve

- **Use real consumption.** The 1.86 million fuel-level readings could give actual consumption instead of purchases, and let the 7-day reorder threshold be tested against actual stockouts.
- **Add holding cost and shelf life.** The project brief said to ignore them, but at slow-selling stations ordering up to full capacity means holding fuel for a long time.
- **Realistic delivery sizes.** The savings assume orders reach the top discount tier. A distribution of delivery sizes would give a realistic range.
- **Discount the tank benefit.** Include inflation and a discount rate in the 5-year view, and test other tank sizes and fuel types.
- **Better purchase-timing test.** Check the weekday effect separately by station and fuel type, since it looks strongest for gasoline, and account for which days deliveries are actually possible.
- **Reproducible station classification.** Replace judging stations by eye with a rule, such as the number of days below the reorder threshold.

## Tools

Python, pandas, NumPy, SciPy, Matplotlib, Seaborn.
