# My Health Vault — food nutrition dataset

This repository publishes the bundled food-nutrition dataset used by the
**My Health Vault** app, so that the Open Food Facts portion is available under
the terms of its licence (share-alike). It is data only; the app itself is a
separate, private project.

## Contents

`food-dataset.csv` — 562 foods with per-100g macros:

| column | meaning |
|---|---|
| `id` | stable identifier; prefix indicates the source |
| `name` | food or product name |
| `kcal_per_100g` | energy per 100 g |
| `protein_per_100g` | protein (g) per 100 g |
| `carbs_per_100g` | carbohydrate (g) per 100 g |
| `fat_per_100g` | total fat (g) per 100 g |
| `default_portion_g` | grams in a default portion |
| `source` | which dataset the row came from |

## Sources and licensing

- **469 rows — Open Food Facts** (`off-` id prefix). UK-filtered branded
  products, retrieved 22 July 2026. © Open Food Facts contributors, made
  available under the **Open Database Licence (ODbL) v1.0**. The `off-` id is
  the Open Food Facts product barcode, so each row is traceable to its source.
- **93 rows — USDA FoodData Central** (`usda-` id prefix). Foundation Foods,
  release 30 April 2026. A work of the U.S. government, in the **public domain**.

The dataset as published here is offered under the **ODbL v1.0** — see
[`LICENSE.md`](LICENSE.md). Anyone receiving the My Health Vault app may obtain
this dataset here.

## Links

- Open Food Facts — https://world.openfoodfacts.org/
- Open Database Licence (ODbL) v1.0 — https://opendatacommons.org/licenses/odbl/1-0/
- USDA FoodData Central — https://fdc.nal.usda.gov/

## Refreshing

When the app's bundled extract (`lib/src/nutrition/food_dataset.dart`) is
regenerated, regenerate `food-dataset.csv` from it and update the retrieval
dates above so the published dataset stays in step with what ships.
