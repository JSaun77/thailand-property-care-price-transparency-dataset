# 2026 Thailand Property Care Price Transparency Index

Open dataset from [Thailand Home Base](https://thailandhomebase.com/).

**Canonical dataset page:** https://thailandhomebase.com/thailand/property-care-price-transparency-index

**Canonical CSV download:** https://thailandhomebase.com/thailand/property-care-price-transparency-index.csv

**Net Yield Calculator:** https://thailandhomebase.com/tools/net-yield-calculator

- **Dataset identifier:** `thb-thailand-property-care-price-transparency-2026-v1`
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **First compiled:** 22 Dec 2026. **Updated:** 23 Dec 2026.

## What is in the dataset

One row for each of the **192 listings** in the Thailand Home Base property care directories for six Thailand destinations: Phuket, Koh Samui, Pattaya, Bangkok, Hua Hin and Chiang Mai. Each row records the destination, business name, Thailand Home Base listing URL, service category, whether the business publishes a price on its own website that Thailand Home Base could confirm, the published price text, the fee basis, the source URL and the date the listing was checked.

**81 of the 192 listings (42.19%) publish a confirmed price.** The other 111 are price on request (110) or publish only a visit frequency (1).

| Destination | Listings | Publish a confirmed price | Share | Price on request |
|---|---|---|---|---|
| Phuket | 115 | 52 | 45.22% | 63 |
| Koh Samui | 30 | 12 | 40.00% | 18 |
| Pattaya | 22 | 10 | 45.45% | 12 |
| Bangkok | 12 | 4 | 33.33% | 8 |
| Hua Hin | 7 | 1 | 14.29% | 6 |
| Chiang Mai | 6 | 2 | 33.33% | 4 |
| All six | 192 | 81 | 42.19% | 111 |

## Files

| File | Description |
|---|---|
| [`thailand-property-care-price-transparency-index-2026.csv`](thailand-property-care-price-transparency-index-2026.csv) | The dataset: UTF-8, comma separated, header row plus 192 data rows. Byte-identical to the canonical CSV on thailandhomebase.com. |
| [`CODEBOOK.md`](CODEBOOK.md) | Column dictionary, scope, methodology, check dates, limitations and suggested citation. |
| [`dataset-jsonld.json`](dataset-jsonld.json) | schema.org `Dataset` metadata (JSON-LD) for the dataset. |
| [`CITATION.cff`](CITATION.cff) | Machine-readable citation metadata (GitHub shows a "Cite this repository" button from this file). |
| [`LICENSE`](LICENSE) | CC BY 4.0 license statement. |

## Columns

`destination`, `business_name`, `thb_listing_url`, `service_category`, `publishes_price`, `published_price_summary`, `fee_basis`, `source_url`, `checked_date`. See [`CODEBOOK.md`](CODEBOOK.md) for definitions and allowed values.

## Limitations (short version)

- These are advertised prices, not what owners actually pay or are quoted.
- The lists are not a complete census of each market.
- "Price on request" means the listing records no price that could be confirmed on the business's own site. It does not mean the business refuses to quote.
- Percentage fees are taken from different figures (gross, net, after platform fees, monthly rent), so two equal percentages can be different costs.
- Samples outside Phuket are small (6 to 30 listings), so one listing changes a percentage by several points.

The full limitations and methodology are in [`CODEBOOK.md`](CODEBOOK.md).

## Work out net rental yield

The [Thailand Home Base Net Yield Calculator](https://thailandhomebase.com/tools/net-yield-calculator) estimates net rental yield after management fees and running costs.

## Suggested citation

Thailand Home Base, 2026 Thailand Property Care Price Transparency Index (thb-thailand-property-care-price-transparency-2026-v1), checked 22 Dec 2026, updated 23 Dec 2026. https://thailandhomebase.com/thailand/property-care-price-transparency-index. Licensed under CC BY 4.0.

## License

This dataset is licensed under the Creative Commons Attribution 4.0 International license (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/. You may share and adapt it for any purpose, including commercially, if you credit Thailand Home Base, link to the license and to the dataset page, and say if you changed it. See [`LICENSE`](LICENSE).
