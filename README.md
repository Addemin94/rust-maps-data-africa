# rust-maps-data-africa

Prebuilt map data of **Africa** for **rust-maps**, a compact OpenStreetMap backend (reverse and
forward geocoding, routing, road snapping, map matching) meant to serve a whole region, and one
day the planet, from a Raspberry Pi.

One of the data repos of the hub [`Addemin94/rust-maps-data`](https://github.com/Addemin94/rust-maps-data),
which lists them in its `index.json` and holds the binaries, the shared pipeline and the planet
diffs.

| What | Where |
|---|---|
| **Map data** (ODbL) | releases `data-YYYY-MM-DD-r<run>` (daily), one set of files per region |
| **`latest.json`**, `graph/` | the newest build of every region and the patch graph; `rust-maps` reads them through the hub's index |
| **This repo's pipeline** | `pipeline/regions.json` (the regions), `pipeline/polys/`, and `.github/workflows/build-maps.yml`, `schedule.yml` (daily, 10:00 UTC) and `bases.yml`, calling the hub's at a pinned commit |

## Regions (58)

`algeria`, `angola`, `benin`, `botswana`, `burkina-faso`, `burundi`, `cameroon`, `cape-verde`, `central-african-republic`, `chad`, `comoros`, `congo-brazzaville`, `congo-kinshasa`, `djibouti`, `egypt`, `equatorial-guinea`, `eritrea`, `eswatini`, `ethiopia`, `gabon`, `gambia`, `ghana`, `guinea-bissau`, `guinea`, `ivory-coast`, `kenya`, `lesotho`, `liberia`, `libya`, `madagascar`, `malawi`, `mali`, `mauritania`, `mauritius`, `mayotte`, `morocco`, `mozambique`, `namibia`, `niger`, `nigeria`, `reunion`, `rwanda`, `saint-helena`, `sao-tome-and-principe`, `senegal`, `seychelles`, `sierra-leone`, `somalia`, `south-africa`, `south-sudan`, `sudan`, `tanzania`, `togo`, `tunisia`, `uganda`, `western-sahara`, `zambia`, `zimbabwe`.

All are cut from openstreetmap.fr's africa extract, downloaded once per re-cut by `bases.yml`
(`rust-maps extract`, polygon in `pipeline/polys/`: osm.fr's extract polygon, or the country
boundary for the countries osm.fr has no extract of: `botswana`, `guinea-bissau`, `liberia`, `libya`, `saint-helena`, `sierra-leone`, `somalia`); the schedule gate re-cuts every
35 days when the extract is newer, and every build rolls the regions forward with the planet's
hourly diffs.

## Licence

The map data is © OpenStreetMap contributors, available under the Open Database License (ODbL
1.0); see [`LICENSE-DATA`](LICENSE-DATA).
