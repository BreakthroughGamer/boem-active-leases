# Gulf OCS Leases & Pipelines: unofficial viewer

A static browser map of two BOEM datasets for the Gulf Outer Continental Shelf:
- **Active Lease Polygons** (data date 2026-12-01; 1,805 leases);
- **Pipeline segments** (`ppl_arcs`, updated 2026-12-01; 15,592 segments).

**Live map:** https://breakthroughgamer.github.io/boem-active-leases/

- **Depth:** optional NOAA nautical chart (official ENC, depths in **feet**). Add `?chart=1` to the link to open with it on. Numbers printed on the Esri Ocean basemap are **metres** (coarse GEBCO model).
- **State/federal boundary:** BOEM Submerged Lands Act line. State waters lie shoreward of it, federal OCS seaward.
- Leases and Pipelines tabs. Colour each by any attribute and filter on every field.
- Hover or tap ⓘ on a legend entry to read what each status means.
- Click a feature to see all of its fields. Click open water for the coordinates and the distance to the nearest lease, the nearest pipeline, the nearest active pipeline and the state/federal boundary.
- Open a sortable table, or export the filtered features to CSV or GeoJSON.
- Find a feature by lease number (`G38177`), block (`MI 528`), pipeline segment number or ROW number.
- The view is stored in the URL, so a copied link opens the same view.
- Everything (Leaflet and the data) is served from this repo. Only the basemap tiles come from outside.

**Data:** BOEM shapefiles from the [BOEM Data Center](https://www.data.boem.gov/), converted from NAD27 to WGS84 with a 3-parameter datum shift (about ±5 m). Pipeline lines are simplified to about 5 m: good for viewing and screening, not for crossing design. Status explanations are plain-English summaries, not legal definitions.

This is not a BOEM product. Check the source data before using it for anything official. Leaflet is © Volodymyr Agafonkin (BSD-2-Clause, see `vendor/leaflet/LICENSE`).
