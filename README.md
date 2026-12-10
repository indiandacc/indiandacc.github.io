# Citizen Sensor Network: live map

https://indiandacc.github.io shows citizen air-quality data for India next to
official and other networks' stations (fetched live from their sources, each
under its own terms).

- `bundles/<publisher>/YYYY-MM-DD.ndjson` + `.manifest.json`: signed daily
  bundles (Ed25519 + ML-DSA-65), hash-chained day to day. Verify them with
  https://github.com/indiandacc/citizen-sensor-network
  (`csn.bundle.verify_directory`). Positions are 5 km grid-cell centres.
- Data licence: ODbL v1.0 ([DATA_LICENSE.md](DATA_LICENSE.md)), attributed to
  "Citizen Sensor Network contributors".
