# Codebook: 2026 Thailand Property Care Price Transparency Index

- **Dataset identifier:** `thb-thailand-property-care-price-transparency-2026-v1`
- **File:** `thailand-property-care-price-transparency-index-2026.csv` (UTF-8, comma separated, header row plus 192 data rows, one row per listing)
- **Download on the site:** https://thailandhomebase.com/thailand/property-care-price-transparency-index.csv
- **Dataset page:** https://thailandhomebase.com/thailand/property-care-price-transparency-index
- **Creator and publisher:** Thailand Home Base (https://thailandhomebase.com/)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
- **First compiled:** 22 Dec 2026. **Updated:** 23 Dec 2026 (1 Phuket listing removed at the owner's request; Mr Property Siam price text updated).

## Column dictionary

| Column | Type | Description | Values |
|---|---|---|---|
| `destination` | text | The destination directory the listing appears in. | `Phuket` (115 rows), `Koh Samui` (30), `Pattaya` (22), `Bangkok` (12), `Hua Hin` (7), `Chiang Mai` (6) |
| `business_name` | text | The business name as shown on its Thailand Home Base listing. | Free text |
| `thb_listing_url` | URL | The Thailand Home Base listing page for the business in that destination. | `https://thailandhomebase.com/<destination>/property-care/<business>` |
| `service_category` | text | The category the listing is filed under on its destination directory page. Category names differ slightly by destination. | Phuket: `Villa and rental management`, `Property care and home watch`, `Pool service`, `Garden service`, `Home inspection and snagging`, `House sitting`. Koh Samui: `Villa and rental management`, `Home care and maintenance`, `Pool and garden service`, `Home inspection and snagging`. Pattaya: `Property and rental management`, `Home care and home watch`, `Pool and garden service`, `Home inspection and snagging`. Hua Hin: `Property and rental management`, `Home care and villa watch`. Bangkok and Chiang Mai: `Property and rental management`. |
| `publishes_price` | yes/no | `yes` if the listing records a price the business publishes on its own website that Thailand Home Base could confirm; `no` otherwise. | `yes` (81 rows), `no` (111 rows) |
| `published_price_summary` | text | The price text as shown on the Thailand Home Base listing, copied as written. For listings that do not publish a price, `Price on request`. Pattaya Pool and Garden Maintenance keeps its live text, "Pool cleaning from a minimum of 2 days a week; standard 3 days a week", which is a visit frequency, not a price. | Free text |
| `fee_basis` | text | What the published price is charged on, read from the listing's own price text, for example a percentage of rental income, of gross or net revenue, after platform fees, or a flat THB amount per month, visit, clean or inspection. | `Not published (price on request)` for 110 rows; `No price: publishes visit frequency only` for 1 row; a short basis description for each of the 81 priced rows |
| `source_url` | URL | The business's own website page that the listing cites as its source ("Source: their website" on the listing). | Free URL |
| `checked_date` | text | The date shown on the Thailand Home Base listing as the date the business's page was checked. | From `27 Oct 2026` to `23 Dec 2026`; some Phuket listings show a range, `27 to 30 Oct 2026` |

## Scope

The dataset covers all six destination directories on thailandhomebase.com: Phuket, Koh Samui, Pattaya, Hua Hin, Chiang Mai and Bangkok. One row is one listing in one destination. Some businesses are listed in more than one destination (for example Lazudi in Phuket, Pattaya and Hua Hin), and each listing is counted where it appears.

| Destination | Listings | Publish a confirmed price | Share | Price on request |
|---|---|---|---|---|
| Phuket | 115 | 52 | 45.22% | 63 |
| Koh Samui | 30 | 12 | 40.00% | 18 |
| Pattaya | 22 | 10 | 45.45% | 12 |
| Bangkok | 12 | 4 | 33.33% | 8 |
| Hua Hin | 7 | 1 | 14.29% | 6 |
| Chiang Mai | 6 | 2 | 33.33% | 4 |
| All six | 192 | 81 | 42.19% | 111 |

## Methodology

1. On 22 Dec 2026, Thailand Home Base read https://thailandhomebase.com/sitemap.xml and listed every destination listing URL.
2. It read each of the six directory pages and recorded each listing's category and whether the page marks it "Published price" or "Price on request".
3. It read each listing page and recorded the price text as shown, the source link and the "checked" date on that page.
4. On 23 Dec 2026, 1 Phuket listing was removed from the directory at the owner's request. It was price on request, so it was removed from the dataset and the counts were recalculated (193 listings became 192; 116 Phuket listings became 115).
5. On 23 Dec 2026, the Mr Property Siam (Koh Samui) price text was updated to the wording on its live listing, and its checked date to 23 Dec 2026.
6. Each priced listing was given a fee basis from its own price text.

A listing counts as publishing a price when its Thailand Home Base listing marks it as publishing a price and the published text includes a price figure: a THB amount, a percentage, a commission, an income split, a placement fee in months of rent, or a membership price. Pattaya Pool and Garden Maintenance is labelled "Published price" on the Pattaya directory, but its text gives only a visit frequency, and the Pattaya fee page lists it with the businesses that have no published THB price, so it is counted as `no`.

The businesses' own websites were not re-read on 22 Dec 2026. The dataset records what the Thailand Home Base listings show, and each row carries the date the listing says the business's page was checked.

## Check dates

| Destination | Checked dates on the listings |
|---|---|
| Phuket | 27 Oct 2026 to 15 Dec 2026 |
| Koh Samui | 16 Dec 2026, 20 Dec 2026 or 23 Dec 2026 |
| Pattaya | 16 Dec 2026 or 20 Dec 2026 |
| Bangkok | 20 Dec 2026 |
| Hua Hin | 20 Dec 2026 |
| Chiang Mai | 20 Dec 2026 |

## Limitations

- These are advertised prices, not what owners actually pay or are quoted.
- The lists are not a complete census of each market. Each destination page says the list is not complete and includes the businesses whose own websites Thailand Home Base could read and check.
- "Price on request" means the listing records no price that could be confirmed on the business's own site. It does not mean the business refuses to quote.
- Percentage fees are taken from different figures (gross, net, after platform fees, monthly rent), so two equal percentages can be different costs.
- Destination lists differ in mix. Bangkok and Chiang Mai list only property and rental managers; Phuket, Koh Samui and Pattaya also list home care, pool, inspection and other services.
- Samples outside Phuket are small (6 to 30 listings), so one listing changes a percentage by several points.
- The Phuket price index CSV (https://thailandhomebase.com/phuket/property-care-price-index.csv) is a different dataset: 75 published prices from 30 businesses.

## Suggested citation

Thailand Home Base, 2026 Thailand Property Care Price Transparency Index (thb-thailand-property-care-price-transparency-2026-v1), checked 22 Dec 2026, updated 23 Dec 2026. https://thailandhomebase.com/thailand/property-care-price-transparency-index. Licensed under CC BY 4.0.

## License

This dataset is licensed under the Creative Commons Attribution 4.0 International license (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/. You may share and adapt it for any purpose, including commercially, if you credit Thailand Home Base, link to the license and to the dataset page, and say if you changed it. See `LICENSE`.
