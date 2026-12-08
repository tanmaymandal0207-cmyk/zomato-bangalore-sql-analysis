# Results

[← Back to README](../README.md)

Query outputs exported from BigQuery as CSV, one file per query. All analysis results are at **restaurant grain** (12,453 restaurants), not listing grain. To check a result, run the linked SQL against your own copy of the data and compare (see *How to reproduce* in the README).

| File | Rows | Produced by | Question |
|---|---|---|---|
| [`v01_data_quality_summary.csv`](v01_data_quality_summary.csv) | 30 | [`03_validation`](../sql/03_validation/) | Row counts, grain and NULL checks behind the cleaning (one check per row, with the query it came from) |
| [`a01_locality_concentration.csv`](a01_locality_concentration.csv) | 15 | [`A01`](../sql/04_analysis/a01_locality_concentration.sql) | Which localities have the largest restaurant presence, and how are they rated? |
| [`a02_investor_high_rated_localities.csv`](a02_investor_high_rated_localities.csv) | 7 | [`A02`](../sql/04_analysis/a02_investor_high_rated_localities.sql) | Which large localities (≥ 500 restaurants) are rated highest? |
| [`a03_online_ordering_adoption.csv`](a03_online_ordering_adoption.csv) | 10 | [`A03`](../sql/04_analysis/a03_online_ordering_adoption.sql) | Where is online-ordering adoption highest (≥ 300 restaurants)? |
| [`a04_high_rating_low_online_adoption.csv`](a04_high_rating_low_online_adoption.csv) | 2 | [`A04`](../sql/04_analysis/a04_high_rating_low_online_adoption.sql) | Where are ratings strong but online adoption low? |
| [`a05_top_cuisines_by_presence.csv`](a05_top_cuisines_by_presence.csv) | 15 | [`A05`](../sql/04_analysis/a05_top_cuisines_by_presence.sql) | Which individual cuisines have the widest presence? |
| [`a06_top_rated_cuisines.csv`](a06_top_rated_cuisines.csv) | 15 | [`A06`](../sql/04_analysis/a06_top_rated_cuisines.sql) | Which cuisines (≥ 100 restaurants) are rated highest? |
| [`a07_locality_cuisine_rating_matrix.csv`](a07_locality_cuisine_rating_matrix.csv) | 20 | [`A07`](../sql/04_analysis/a07_locality_cuisine_rating_matrix.sql) | Which locality × cuisine pairs are rated highest? |
| [`a08_cuisine_diversity_and_online_adoption.csv`](a08_cuisine_diversity_and_online_adoption.csv) | 12 | [`A08`](../sql/04_analysis/a08_cuisine_diversity_and_online_adoption.sql) | Which localities combine cuisine diversity with online adoption? |
| [`a09_pareto_by_locality.csv`](a09_pareto_by_locality.csv) | 54 | [`A09`](../sql/04_analysis/a09_pareto_by_locality.sql) | Do 20% of restaurants take 80% of votes, city-wide and in each locality (≥ 50 restaurants)? |
| [`a10_table_booking_vs_rating.csv`](a10_table_booking_vs_rating.csv) | 6 | [`A10`](../sql/04_analysis/a10_table_booking_vs_rating.sql) | Do restaurants with table booking rate higher once price is held constant? |
| [`a11_supply_gaps_by_locality.csv`](a11_supply_gaps_by_locality.csv) | 15 | [`A11`](../sql/04_analysis/a11_supply_gaps_by_locality.sql) | Which locality × price band cells draw more votes per restaurant than expected (supply gaps)? |
| [`a12_chains_vs_independents.csv`](a12_chains_vs_independents.csv) | 16 | [`A12`](../sql/04_analysis/a12_chains_vs_independents.sql) | Do chain outlets out-perform independent restaurants, overall and by format? |
| [`a13_most_liked_dishes.csv`](a13_most_liked_dishes.csv) | 15 | [`A13`](../sql/04_analysis/a13_most_liked_dishes.sql) | Which dishes do customers single out most, and do restaurants known for them rate higher? |
| [`a14_listing_categories.csv`](a14_listing_categories.csv) | 7 | [`A14`](../sql/04_analysis/a14_listing_categories.sql) | Which listing categories (Delivery, Dine-out, Buffet …) are crowded or premium? |
| [`a15_affordable_quality_by_locality.csv`](a15_affordable_quality_by_locality.csv) | 11 | [`A15`](../sql/04_analysis/a15_affordable_quality_by_locality.sql) | Which localities have the most good (4.0+) and affordable (≤ ₹500 for two) restaurants? |
| [`a16_new_restaurants_by_locality.csv`](a16_new_restaurants_by_locality.csv) | 11 | [`A16`](../sql/04_analysis/a16_new_restaurants_by_locality.sql) | Where are new (not yet rated) restaurants opening? |
| [`a17_cuisine_price_positioning.csv`](a17_cuisine_price_positioning.csv) | 37 | [`A17`](../sql/04_analysis/a17_cuisine_price_positioning.sql) | Which cuisines are priced as premium and which as value? |
| [`a18_hero_restaurants_by_locality.csv`](a18_hero_restaurants_by_locality.csv) | 11 | [`A18`](../sql/04_analysis/a18_hero_restaurants_by_locality.sql) | Where are the hero restaurants (4.5+ rating, 1,000+ votes)? |
| [`a19_online_ordering_targets.csv`](a19_online_ordering_targets.csv) | 15 | [`A19`](../sql/04_analysis/a19_online_ordering_targets.sql) | Which well-rated, popular restaurants still don't take online orders? |
| [`a20_rating_distribution.csv`](a20_rating_distribution.csv) | 6 | [`A20`](../sql/04_analysis/a20_rating_distribution.sql) | How are restaurants spread across rating bands, and where do the votes go? |
| [`a21_premium_share_by_locality.csv`](a21_premium_share_by_locality.csv) | 19 | [`A21`](../sql/04_analysis/a21_premium_share_by_locality.sql) | Which large localities have the most premium (₹1,000+) restaurants? |
| [`a22_engagement_by_format.csv`](a22_engagement_by_format.csv) | 11 | [`A22`](../sql/04_analysis/a22_engagement_by_format.sql) | Which restaurant formats earn the most votes per outlet? |
| [`a23_table_booking_by_locality.csv`](a23_table_booking_by_locality.csv) | 12 | [`A23`](../sql/04_analysis/a23_table_booking_by_locality.sql) | Where do restaurants already take table bookings? |
| [`a24_cuisine_breadth_vs_rating.csv`](a24_cuisine_breadth_vs_rating.csv) | 5 | [`A24`](../sql/04_analysis/a24_cuisine_breadth_vs_rating.sql) | Do specialists (1–2 cuisines) rate higher than generalists? |
| [`a25_low_rated_share_by_locality.csv`](a25_low_rated_share_by_locality.csv) | 10 | [`A25`](../sql/04_analysis/a25_low_rated_share_by_locality.sql) | Which localities have the highest share of restaurants rated below 3.0? |
| [`a26_zero_vote_listings_by_locality.csv`](a26_zero_vote_listings_by_locality.csv) | 20 | [`A26`](../sql/04_analysis/a26_zero_vote_listings_by_locality.sql) | Where are dormant (zero-vote) listings concentrated? |

Case-study outputs (C01–C04) are kept with the case study in [`case-studies/01-popular-isnt-loved/results`](../case-studies/01-popular-isnt-loved/results/).
