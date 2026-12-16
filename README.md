# Gulf OCS & Texas Coast Energy Infrastructure: unofficial viewer

A static browser map that combines offshore and onshore energy infrastructure datasets.

**Live map:** https://breakthroughgamer.github.io/boem-active-leases/

| Tab | Dataset | Source | Data date |
|---|---|---|---|
| Leases | Active lease polygons | [BOEM](https://www.data.boem.gov/Mapping/Files/actlease.zip) | 2026-12-01 |
| Blocks | OCS lease blocks, flagged by whether an active lease covers them (loaded on demand) | [BOEM](https://www.data.boem.gov/Mapping/Files/blocks.zip) | 2019-11 metadata, file 2025-02 |
| Pipelines | Pipeline segments | [BOEM](https://www.data.boem.gov/Mapping/Files/ppl_arcs.zip) | 2026-12-01 |
| Platforms | Platform structures | [BOEM](https://www.data.boem.gov/Mapping/Files/platform.zip) | 2026-12-01 |
| Power lines | Electric transmission lines, Texas coast | [HIFLD archive](https://services2.arcgis.com/FiaPA4ga0iQKduv3/arcgis/rest/services/US_Electric_Power_Transmission_Lines/FeatureServer/0) | source data to 2024-09 |
| Substations | Electric substations, Texas coast | [HIFLD](https://services.arcgis.com/HQ0xoN0EzDPBOEci/ArcGIS/rest/services/Substations/FeatureServer/0) | source data to **2020-04** |
| Plants | Power plants with operable MW, Texas coast | [EIA-860 2025](https://www.eia.gov/electricity/data/eia860/) | 2025 |

Also on the map:
- a NOAA nautical chart, with depths in **feet** (add `?chart=1` to the link);
- the BOEM state/federal (Submerged Lands Act) boundary.

**Using the map:**
- Colour by any attribute, and filter on every field.
- Hover or tap ⓘ for status meanings.
- Open a sortable table, or export to CSV or GeoJSON.
- Click open water for straight-line distances to the nearest lease, pipeline, platform, power line, substation and plant, the nearest 138 kV and 345 kV lines, and the state/federal boundary.
- Links: `?tab=substations` opens a tab, and `#zoom/lat/lon` sets the view.

**Two things this map cannot tell you:**
- A block with no active lease is **not** necessarily available to lease. BOEM lease sales, deferrals and withdrawals decide that.
- Being near a line or substation is **not** evidence of available grid capacity. That needs a utility or ERCOT interconnection study.

BOEM geometry was converted from NAD27 to WGS84 with a 3-parameter shift (about ±5 m). The lines are simplified to about 2–5 m: good for screening, not for design. This viewer is not a BOEM, DHS, NOAA or EIA product. Leaflet is © Volodymyr Agafonkin (BSD-2-Clause).
