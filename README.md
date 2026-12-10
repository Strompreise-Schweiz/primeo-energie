# Primeo Energie Suisse SA

[![VSE 1.0.0](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Fprimeo-energie%2Fbadges%2Fvse-1.0.0.json)](data/checks.json)
[![VSE 1.0.1](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Fprimeo-energie%2Fbadges%2Fvse-1.0.1.json)](data/checks.json)

The badges show whether the yearly tariff file the utility publishes follows the
[OpenAPI definitions of the VSE](https://github.com/Strompreise-Schweiz/tariff-core/tree/main/schemas/vse). Details in [`data/checks.json`](data/checks.json).

Tariff data of Primeo Energie Suisse SA, published by the [Strompreise Schweiz](https://github.com/Strompreise-Schweiz)
initiative, not by the utility itself. All logic lives in
[`tariff-core`](https://github.com/Strompreise-Schweiz/tariff-core); this repo holds configuration,
corrections and data. Prices exclude VAT.

| What | Stable URL |
|---|---|
| Everything of this utility | `https://data.strompreise-schweiz.ch/primeo-energie/index.json` |
| All tariffs of a year | `https://data.strompreise-schweiz.ch/primeo-energie/tariffs/<year>.json` |
| Day prices of a dynamic tariff, today and tomorrow | `https://data.strompreise-schweiz.ch/primeo-energie/tariffs/current/<tariff>.json` |
| Day prices of a dynamic tariff, one day | `https://data.strompreise-schweiz.ch/primeo-energie/tariffs/<year>/<tariff>/<date>.json` |

`customerGroups` in the yearly file says which tariffs belong together: `standard` is the basic supply of a household. Nothing is summed.

## Where what is

| Folder | Holds | Changed by |
|---|---|---|
| [`config/source.json`](config/source.json) | where the data comes from | a person |
| `curation/<year>.json` | corrections and customer groups, each with a reason | a person |
| `data/sources/` | the files of the utility, unchanged: the yearly file and in `days/` what the APIs sent | GitHub Actions |
| `data/tariffs/` | all tariffs, repaired to VSE 1.0.1 and corrected, with the day prices of the dynamic tariffs | GitHub Actions |
| [`data/checks.json`](data/checks.json) | what is wrong with all of the above | GitHub Actions |

## Fixing the data

1. [`data/checks.json`](data/checks.json) lists what is wrong, per year. `owner` says who has to act:
   `utility` (wrong in the file of the utility), `project` (curation or configuration here) or `none`.
2. Fix it in `curation/<year>.json`, each change with a `reason`. The
   [table in tariff-core](https://github.com/Strompreise-Schweiz/tariff-core#what-a-person-does) says
   which entry fixes what.
3. Push. "Update tariffs" rebuilds `data/`. The file of the utility stays unchanged in `data/sources/`.
