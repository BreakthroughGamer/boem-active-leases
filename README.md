# Gulf OCS Active Leases: unofficial viewer

A static browser map of BOEM's **Active Lease Polygons** for the Gulf Outer Continental Shelf (data date 2026-12-01, 1,805 leases).

**Live map:** https://breakthroughgamer.github.io/boem-active-leases/

- Colour leases by any attribute, and filter on every field: status, area, dates, acreage, royalty, bid system, sale and more.
- Click a lease to see all of its fields, with the BOEM field definitions on hover.
- Open a sortable table, or export the filtered leases to CSV or GeoJSON.
- Find a lease by number (`G38177`) or by block (`MI 528`, `GC`).
- The view is stored in the URL, so a copied link opens the same view.

**Data:** BOEM "Active Lease Polygons" shapefile (`al_20261201`) from the [BOEM Data Center](https://www.data.boem.gov/). Polygons were converted from NAD27 to WGS84 with a 3-parameter datum shift (about ±5 m).

This is not a BOEM product. Check the source data before using it for anything official.
