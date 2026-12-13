# Data attribution and reuse notice

The MIT License applies only to this repository's original code and
documentation. The data below keeps its own license, and attribution must stay
attached when you redistribute it.

## Open Food Facts

Meal Mapper uses a curated snapshot derived from Open Food Facts, plus a subset
of its ingredient taxonomy.

- Database source: [Open Food Facts](https://world.openfoodfacts.org/)
- API documentation: [Open Food Facts API](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- Database license: [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/)
- Individual database contents: [Database Contents License](https://opendatacommons.org/licenses/dbcl/)
- Product images: [Creative Commons Attribution-ShareAlike](https://creativecommons.org/licenses/by-sa/3.0/), as published by Open Food Facts

The snapshot manifest (`data/fixtures/manifest.json`) records the exact API
request URLs, retrieval time, schema version, record count and fixture hash.
Transformed fields are described in `docs/03_DATA_CONTRACT.md`.

## English Wikibooks Cookbook

`data/recipe_network/wikibooks-recipes.json` holds 320 recipes from the
[English Wikibooks Cookbook](https://en.wikibooks.org/wiki/Cookbook), by
Wikibooks contributors, under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each recipe
keeps its page and revision URL. Ingredient names and summaries were
normalized.

## Wikimedia Commons images

`data/recipe_network/recipe-images.json` lists the 70 recipe images in
`frontend/public/recipe-images/` with the author, license and source URL of
each file. Each image is used under that file's license.

## USDA FoodData Central

`data/usda_pantry/` holds 733 pantry ingredients from
[USDA FoodData Central](https://fdc.nal.usda.gov/) (Foundation and SR Legacy),
which is public-domain data.

## Disclaimer

Product facts are crowdsourced label data. Meal Mapper is not dietary, allergy
or medical advice. Check the physical product label.
