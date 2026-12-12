# Dutch and Patience Islands in 3D

A lidar model of the forests on Dutch Island and Patience Island in Narragansett Bay, Rhode Island. It covers land cover at 0.5 m, every tree 5 m and taller as its own crown, the tallest trees in 3D, and canopy change since 2011.

Produced by PPLT-AGIKS, Pocasset Pokanoket Land Trust, December 2026.

## Viewing the model

The live viewer is at https://ryanpocasset.github.io/DutchPatience3D/. To run it locally, serve the folder rather than double-clicking `index.html`, since the page loads its data with `fetch`:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000.

Pick an island and colour the points by land cover, true colour, ground relief, height, leaf type, condition or 2011–22 growth. Zooming in loads the full 2022 point cloud around the view in 64 m tiles: 11.4 million points on Dutch, 17.8 million on Patience. To see structures on the ground, colour by ground relief and set Show to ground only. The canopy drops away, and on Dutch the batteries, gun pits, foundations and roads of Fort Greble stand out. Edge shading darkens breaks in depth; turn it off when looking at canopy. Click any tree to see its measurements or isolate it at full density.

## Contents

| Path | What it is |
|---|---|
| `index.html`, `data/` | The 3D viewer (three.js) and its data: a thinned point cloud per island, the full 2022 point cloud (noise removed) in 64 m tiles under `data/*_tiles/`, tree records, and the NAIP 2023 and ground-relief images that colour the points. Binary arrays are packed into lossless PNGs. |
| `tables/Dutch_Patience_forest_tables.xlsx` | Forest tables: summary, composition, condition, change 2011–2022, tallest 25 per island, tree inventory, methods. |
| `tables/Tree_inventory_2022.csv` | One row per tree ≥ 5 m (9,638 trees): heights above ground and sea level, crown size, leaf type, condition, growth, coordinates. |
| `METHODS.md` | Sources, processing steps, accuracy and limits. |
| `analysis/` | The working notebook and helper module that built everything. |
| `gis/` | GIS packages, one zip per dataset, each with a README: land cover, tree crowns, treetops, canopy change 2011–2022, canopy height 2014/2022, and 3D models (OBJ) of the 25 tallest trees per island. |

The classified 2022 point clouds (LAZ with TreeID, LandCover and height above ground; 96 MB for Dutch, 168 MB for Patience) are kept out of the repository because of GitHub's file-size limit and are distributed separately.

## Headline numbers

| | Dutch Island | Patience Island |
|---|---|---|
| Land area | 39.0 ha | 86.2 ha |
| Trees ≥ 5 m (2022) | 1,533 | 8,105 |
| Tallest tree | 25.34 m; treetop 34.30 m above sea level | 25.56 m; treetop 38.85 m above sea level |
| Woody cover ≥ 2 m, 2011 → 2022 | 59.0% → 43.3% | 58.1% → 59.5% |
| Canopy lost / gained since 2011 | 8.62 / 5.73 ha | 8.43 / 15.72 ha |
| Crowns ≥ 5 m gone since 2011 | 574 | 68 |
| Median tree height growth 2011–2022 | 1.47 m | 1.39 m |

Most of the canopy lost on Dutch is vine and shrub thicket now and stays green in summer imagery. That fits canopy collapsing under vines, but it needs a field check.

## Data

- USGS 3DEP Rhode Island statewide lidar, QL1, March 2022 (leaf-off)
- USGS Rhode Island lidar, spring 2011 (leaf-off)
- NOAA NGS post-Sandy topobathy lidar, July–August 2014 (leaf-on; covers Dutch Island only)
- FEMA coastal lidar, November 2009–February 2010 (supporting check only)
- USDA NAIP 4-band imagery, 2014–2025, via Microsoft Planetary Computer
- NOAA C-CAP 2016 high-resolution land cover and 2021 canopy, for comparison

Coordinates are EPSG:6348 (NAD83(2011) / UTM zone 19N, metres). Elevations are NAVD88 (GEOID18) metres, within about 0.1 m of present mean sea level.

## License

All rights reserved; see `LICENSE`. The source lidar and imagery are public-domain US government data and remain available from their providers.
