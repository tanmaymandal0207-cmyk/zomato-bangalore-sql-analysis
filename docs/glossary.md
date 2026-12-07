# Glossary

[← Back to README](../README.md)

Terms used in the SQL, the results and this repository. Column-level detail is in the [data dictionary](data_dictionary.md); every cleaning decision is in the [data-quality log](data_quality_log.md).

## Grain

| Term | Meaning here |
|---|---|
| **Listing** | One row of the raw scrape: a restaurant shown in one listing context (`listed_in_type` × `listed_in_city`). 51,717 rows |
| **Restaurant** | One real restaurant: `restaurant_id = REGEXP_EXTRACT(url, r'^[^?]+')`, the URL without its `?context=` query string. 12,453 restaurants |
| **Listing grain / restaurant grain** | Counting per row vs per restaurant. All analysis (A01–A26, C01–C04) runs at restaurant grain, because counting listings inflates restaurant counts about 4× and distorts ratings |
| **Snapshot** | One of a restaurant's listing rows. The restaurant-grain layer keeps the highest-vote snapshot |
| **Locality** | `location`: the neighbourhood the restaurant is in |
| **Listing zone** | `listed_in_city`: the zone Zomato listed it under. Kept as a separate dimension, because one locality can appear under up to 21 zones |
| **Listing category** | `listed_in_type`: Delivery, Dine-out, Buffet, Cafés, and so on |

## Cleaning

| Term | Meaning here |
|---|---|
| **Raw table** | The table as exported from the source. Never modified |
| **Clean layer** | Typed, standardised table built next to the raw one; original values are kept beside cleaned columns |
| **`SAFE_CAST` failure** | A value that would not convert to the target type. Counted separately from NULLs that were already in the source |
| **NULL parity** | Check that cleaning created no new NULLs (e.g. cost NULLs = 346 before and after) |
| **`NEW` rating** | `rate` value for a restaurant not yet rated. `NEW`, `-` and NULL all become a NULL rating, never zero |
| **Multi-value column** | `rest_type`, `cuisines`, `dish_liked`: comma-separated lists. Kept as text and split with `UNNEST` only at analysis time |

## Measures

| Term | Meaning here |
|---|---|
| **Rating** | Numeric part of `rate` (e.g. `3.9/5` → 3.9). Averages use rated restaurants only |
| **Votes** | Number of user ratings; used as a proxy for how much a restaurant is seen and used |
| **Cost for two** | `approx_cost_cleaned`, in ₹. Price bands: ≤ 300 · 301–600 · 601–1,000 · 1,000+ |
| **Online-ordering adoption** | Share of restaurants that take online orders |
| **Chain outlet / independent** | Restaurant whose exact name appears on 5+ restaurants city-wide, vs every other restaurant |
| **80/20 (Pareto) test** | Share of restaurants that hold 80% of votes; 14.8% city-wide |
| **Gini** | Concentration of votes across restaurants, from 0 (even) to 1 (all in one); 0.824 city-wide |
| **Hero restaurant** | Rated 4.5+ with 1,000+ votes |
| **Supply gap** | A locality × price-band cell whose restaurants draw more votes per outlet than the locality and price band predict |
| **Dormant listing** | A listing with zero votes |
