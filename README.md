# Blinkit grocery sales analysis

[Power BI report](Blinkit-Dashboard.pbix) · [Full-size dashboard](Blinkit-Dashboard.png)

**Which outlet format accounted for the most sales?** Supermarket Type 1 contributed 787.55K of approximately 1.20M in the sample. Its share of sales was close to its share of item records. The difference in total sales is easier to understand once we compare the number of records across formats.

[![Blinkit sales report showing outlet types, location tiers, item counts and average ratings](Blinkit-Dashboard.png)](Blinkit-Dashboard.png)


## Project brief

- **Objective** — Compare sales across outlet types, locations and product categories.
- **Why it matters** — A format can lead in total sales simply because it has more item records.
- **Approach** — Read the totals together with record counts and average sales per record.
- **End goal** — Use the dashboard to explain what drives the ranking in this sample.

## Compare outlet formats

| Outlet type | Total sales | Item records | Average sales per record |
| --- | ---: | ---: | ---: |
| Supermarket Type 1 | 787.55K | 5,577 | 141.21 |
| Grocery Store | 151.94K | 1,083 | 140.29 |
| Supermarket Type 2 | 131.48K | 928 | 141.68 |
| Supermarket Type 3 | 130.71K | 935 | 139.80 |

The highest and lowest average sales per record differ by just **1.88**. Store-level performance would require a separate comparison using the number of outlets and how long each was operating.

## Explore the report

1. Download the [PBIX file](Blinkit-Dashboard.pbix) and open it with Power BI Desktop.
2. Select an outlet size, location tier or item type in the filter panel.
3. Compare **No of Items** with **Total Sales** in the category chart. The preview shows 1.23K fruit and vegetable records and 1.20K snack food records. Switch to sales before drawing a conclusion about revenue.
4. Compare the location tiers. In the unfiltered preview, Tier 3 leads at 472.13K, followed by Tier 2 at 393.15K and Tier 1 at 336.40K.
5. Use the outlet establishment chart to compare sales grouped by the year outlets opened. This does not measure annual sales growth.

## Data and tools

The report uses the Blinkit Grocery Data sample from Kaggle. The outlet matrix covers 8,523 item records. The headline card rounds that count to 9K. The figures describe this dataset and should not be treated as company-wide reporting.

- **Power Query** prepares item attributes and outlet information.
- **DAX** measures summarise sales, item counts and ratings.
- **Power BI Desktop** connects the filters, category charts and outlet matrix.

## Check the headline number

With all filters cleared, divide the Type 1 sales total by its item count. The rounded figures give 787,550 ÷ 5,577 ≈ 141.21 per record. Repeat for Type 2 and compare the two averages before ranking outlets by total sales.
