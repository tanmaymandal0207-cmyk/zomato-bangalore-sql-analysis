# 01 · Profiling

[← Back to README](../../README.md)

Column-by-column profiling of the raw table `restaurants` (51,717 rows, every column `STRING`). These scripts only read; nothing here changes data. Each file is one section of the original console script in [`00_source`](../00_source/), kept verbatim.

Run them first, in any order. Findings and decisions are logged in the [data-quality log](../../docs/data_quality_log.md).

| Script | Column(s) profiled | What it found |
|---|---|---|
| [`00_schema_and_sample.sql`](00_schema_and_sample.sql) | All | Schema and a sample of rows |
| [`01_online_order_book_table.sql`](01_online_order_book_table.sql) | `online_order`, `book_table` | Clean `Yes` / `No`; no NULLs or blanks |
| [`02_rate.sql`](02_rate.sql) | `rate` | Spacing around `/`; 7,775 NULL · 2,208 `NEW` · 69 `-` |
| [`03_votes.sql`](03_votes.sql) | `votes` | Stored as text; every value converts to a number |
| [`04_approx_cost_for_two.sql`](04_approx_cost_for_two.sql) | `approx_cost_for_two_people` | Thousands separators (`1,800`); 346 NULL |
| [`05_name.sql`](05_name.sql) | `name` | No NULLs or whitespace problems |
| [`06_address.sql`](06_address.sql) | `address` | 2 rows with repeated internal whitespace |
| [`07_location_listed_in_city.sql`](07_location_listed_in_city.sql) | `location`, `listed_in_city` | 21 NULL locations; one location sits under up to 21 listing zones, so the two are kept separate |
| [`08_rest_type.sql`](08_rest_type.sql) | `rest_type` | 227 NULL; comma-combined types |
| [`09_cuisines.sql`](09_cuisines.sql) | `cuisines` | 45 NULL; comma-separated multi-values |
| [`10_dish_liked.sql`](10_dish_liked.sql) | `dish_liked` | 28,078 NULL (54%) |
| [`11_phone_type_menu_reviews.sql`](11_phone_type_menu_reviews.sql) | `phone`, `listed_in_type`, `menu_item`, `reviews_list` | 1,208 NULL phones; 7 listing categories; whitespace in phone and menu text |
| [`12_discovery_just_bake.sql`](12_discovery_just_bake.sql) | One brand's outlets | First look at how one restaurant repeats across listings: the lead into the restaurant-grain finding |

Next step: [`02_cleaning`](../02_cleaning/).
