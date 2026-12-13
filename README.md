# PdS map data

Data bundles for the PdS app (Portes du Soleil ski and walking map), published automatically as
[releases](../../releases). The app downloads `releases/latest/download/manifest.json` and then only the files
that changed. Files are compressed with raw DEFLATE; `manifest.json` lists each file's URL and SHA-256.

Contents: pistes and lifts (OpenSkiMap), footpaths, hiking routes, huts, restaurants, bars, public transport and
peaks (OpenStreetMap), plus a SQLite search index.

## Licence
This data is derived from OpenStreetMap and OpenSkiMap and is made available under the
[Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).

© OpenStreetMap contributors · Ski data © [OpenSkiMap.org](https://openskimap.org) / OpenStreetMap contributors

## Privacy
See the app's [privacy policy](PRIVACY.md).
