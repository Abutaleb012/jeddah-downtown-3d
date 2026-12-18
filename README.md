# Downtown Jeddah in 3D · جدة البلد في ثلاثة أبعاد

An interactive 3D map of the buildings still standing in downtown Jeddah and Al-Balad in late 2026, with the land cleared since 2020, street and landmark names in English and Arabic, and Esri base maps (night, light, satellite).

**Live map:** https://abutaleb012.github.io/jeddah-downtown-3d/

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The map page (deck.gl 9.1, no build step) |
| `data/buildings.json` | 8,777 building outlines: 4,282 standing and 4,495 cleared since 2020, with estimated heights |
| `data/roads.json` | 1,167 OpenStreetMap streets |

## Method in short

- **Outlines:** OpenStreetMap where hand-traced, otherwise Microsoft 2024 footprints via GlobalBuildingAtlas (TU Munich).
- **Cleared since 2020:** Sentinel-2 median composites, late 2020 vs November 2026.
- **Heights:** GlobalBuildingAtlas ranking within each 100 m cell, scaled to the GHS-BUILT-H 2018 cell average, capped at three times the footprint width and rounded to whole floors (3.5 m). OSM floor tags and the National Commercial Bank tower's published 126 m (CTBUH) are used where known. Single heights are approximate (about ±10 m).

## Sources and licenses

- Building outlines © OpenStreetMap contributors and Microsoft Building Footprints, both ODbL, via GlobalBuildingAtlas (Zhu et al., 2025).
- Heights: GlobalBuildingAtlas GBA.Height; GHS-BUILT-H R2023A, European Commission JRC (CC BY 4.0).
- Change detection: contains modified Copernicus Sentinel data 2020 and 2026.
- Streets and names © OpenStreetMap contributors (ODbL).
- Base maps: Esri World Imagery and Esri Light/Dark Gray Canvas (Esri, Maxar, Earthstar Geographics, HERE, Garmin, and the GIS User Community), loaded live.

The derived building data in `data/` is shared under the ODbL, as required by its OpenStreetMap and Microsoft sources.

Map by Ali Abutaleb, PhD.
