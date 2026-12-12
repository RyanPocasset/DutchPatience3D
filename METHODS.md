# Dutch and Patience Islands: 3D forest model, methods and limits

PPLT-AGIKS lidar analysis, December 2026. Coordinates EPSG:6348 (NAD83(2011) / UTM zone 19N, metres); elevations NAVD88 (GEOID18) metres, which sits within about 0.1 m of present mean sea level at Newport.

## What the package holds

- **3D model** (web page): 2022 lidar thinned for display (600,000 points on Dutch, 950,000 on Patience); zooming in loads every 2022 return not flagged as noise or withheld, in 64 m tiles (11,399,907 and 17,805,738). Colour by land cover, true colour (NAIP 2023), ground relief (a multi-directional hillshade of a 0.5 m ground model, relief doubled), height, leaf type, condition or 2011–22 growth; hide points above a chosen height to see the ground; click a tree to isolate it.
- **Forest tables** (Sheet, downloads as .xlsx): summary, composition, condition, change 2011–2022, the 25 tallest trees per island, and an inventory of all 9,638 trees ≥ 5 m.
- **GIS zips**, one per dataset: land cover; tree crowns; treetops; canopy change 2011–2022; canopy height 2014 and 2022; the classified 2022 point cloud of each island; 3D models of the 25 tallest trees per island. Each zip has a README with its files and fields.

## Data

| Epoch | Source | Season | Returns per m² | Use |
|---|---|---|---|---|
| 2022 (26–30 Mar) | USGS 3DEP RI_Statewide_D22, QL1 | leaf-off | 28 Dutch, 20 Patience | ground, heights, trees, land cover |
| 2011 (spring) | USGS ARRA-LFTNE Rhode Island | leaf-off | 2.3 | change 2011–2022 |
| 2014 (Jul–Aug) | NOAA NGS post-Sandy topobathy, Dutch only | leaf-on | ~35 | leaf type, summer thicket |
| 2009–10 (Nov–Feb) | FEMA coastal MA & RI | leaf-off | — | supporting check only |
| 2014–2025 | NAIP 4-band (2014, 2016, 2018, 2021, 2023, 2025) | summer | — | greenness, condition, true colour |
| 2016 / 2021 | NOAA C-CAP high-resolution land cover / canopy | — | — | comparison only |

Patience has no leaf-on lidar.

## Processing

1. **Alignment.** Every epoch was fit to the 2022 ground on sloped terrain: shifts ≤ 0.25 m horizontally and 0.02–0.19 m vertically, leaving 5–8 cm median absolute differences. The 2022 ground matches the USGS 1 m DEM within 1 cm. Each NAIP year was shifted 0.3–4 m onto the lidar canopy.
2. **Heights.** Ground model at 1 m from 2022 ground returns; canopy height model at 0.5 m. Tree height = highest 2022 return in the crown minus the ground under that treetop. Where ground relief within 3 m exceeds 2 m (walls, fort works, bluffs: 228 trees on Dutch, 143 on Patience) the height above the highest ground within 3 m is also given, and ranking uses it.
3. **Trees.** Marker-controlled watershed on the smoothed 0.5 m canopy model from local maxima ≥ 5 m; neighbouring tops were kept apart only where the canopy dips ≥ 2 m between them; crowns trimmed below 35% of tree height. Segments under 2 m² that touched another crown were spurious second tops on porous leaf-off crowns and were merged into that crown (206 on Dutch, 1710 on Patience); the receiving tree keeps its leaf type, condition and greenness, takes the higher top, and its crown size, crown base and volume were re-measured. 15 'crowns' near Dutch Island Light and on the fort were structures and were removed. Result: 1,533 trees on Dutch and 8,105 on Patience.
4. **Leaf type.** A two-group mixture model on leaf-off crown closure (first returns ≥ 2 m ÷ all first returns) and single-return share, fit on Patience and applied to both islands. On Dutch, the 2014 leaf-on vs 2022 leaf-off closure overrides it where clear (closure gain < 0.08 with closure ≥ 0.65: evergreen; gain > 0.18: deciduous). Between 0.3 and 0.7 probability: mixed/uncertain. Crowns with too few returns: unknown.
5. **Condition.** Each crown's median summer NDVI against the median of tall crowns (≥ 8 m) of the same leaf type in the same year. Dead/dying: 2023–25 NDVI ≥ 0.20 below that; stressed/declining: ≥ 0.12 below, or ≥ 0.10 below after a fall of ≥ 0.08 since 2014–18. Crowns under 10 m² are not assessed.
6. **Land cover (0.5 m).** Trees ≥ 5 m take their crown's class (deciduous, evergreen or dead/dying); shrub/vine thicket 0.5–5 m; grass/herbaceous under 0.5 m above 1.2 m NAVD88 and salt marsh/wet meadow below it; bare ground and rock/structure where not green; water. Leaf-off 'grass' that the 2014 leaf-on lidar showed ≥ 1.5 m tall became thicket on Dutch (8.22 ha); on Patience a gradient-boosting model trained on that Dutch evidence (held-out AUC 0.84, balanced accuracy 0.76) did the same at p ≥ 0.7 (6.63 ha).
7. **Change 2011–2022.** 2022 returns thinned at random to the 2011 density (p = 0.081 Dutch, 0.11 Patience); canopy maxima on 2 m cells for both years; gain or loss where height changed ≥ 2 m, single-cell patches dropped. Lost crowns: 2011 local maxima ≥ 5 m (≥ 3 supporting returns) with no 2022 canopy ≥ 2 m within about 2 m. Tree growth = 2022 treetop minus the 2011 maximum within 1.5 m, less the undershoot that thinning 2022 to 2011 density produces (median 0.64 m Dutch, 0.66 m Patience).
8. **3D tree models.** Crown envelopes of the 25 tallest trees on each island: 1 m height slices × 12 compass sectors, radius = 90th percentile of the tree's 2022 returns in each bin, gaps interpolated and lightly smoothed, closed at the crown base and the treetop. Stems are schematic (0.15 m radius, straight to the ground): stem diameter was not estimated. Envelope volume is a median 54% of the convex-hull volume in the tables (range 17%–82%).

## Main results

- Tallest trees: Dutch #1 25.34 m, treetop 34.30 m above sea level (41.505042, -71.400684); Patience #1 25.56 m, treetop 38.85 m (41.655447, -71.361554). Dutch's highest treetop above sea level is 41.94 m, a shorter tree on high ground.
- Trees ≥ 5 m: 1,533 on Dutch (39/ha), 8,105 on Patience (94/ha). Evergreens hold 10% of crown area on Dutch and 42% on Patience, and the tallest Patience trees are evergreen.
- Woody cover ≥ 2 m (density-matched): Dutch 59.0% → 43.3% (loss 8.62 ha, gain 5.73 ha, 574 crowns ≥ 5 m gone); Patience 58.1% → 59.5% (loss 8.43 ha, gain 15.72 ha, 68 crowns gone).
- Median height growth 2011–2022: 1.47 m on Dutch and 1.39 m on Patience (about 0.13 m a year).
- Condition: 27 dead/dying and 76 stressed crowns on Dutch, 4 and 82 on Patience.

## Accuracy and limits

- **No field validation.** Leaf type, condition and land cover are remote-sensing classes, not species or ground-truthed condition.
- **Heights** are more likely slightly low than high: lidar can miss the very tip, more so in leaf-off deciduous crowns. QL1 ground is accurate to roughly a decimetre in the open; under dense canopy and on walls it is the main height error, which is why steep-ground trees carry a second height.
- **Crowns** are automatic. Neighbours with touching crowns can be merged and one large crown can be split; understory trees under taller canopy are not counted. Counts are crowns ≥ 5 m resolved in leaf-off lidar.
- **Leaf type** agreed with NOAA C-CAP 2016 forest type on 80% of Patience crowns and 76% of Dutch crowns that C-CAP maps as one forest type (checked before the fragment merge); C-CAP maps almost no evergreen forest on Dutch.
- **Land cover** agrees with NOAA C-CAP 2016 on 48% (Dutch) and 55% (Patience) of land across seven broad groups. The disagreement sits in two places: the shoreline, where lidar sees beach or rock that C-CAP maps as water or marsh (3.4 ha on Dutch, 9.3 ha on Patience; tide stage and a moving shore), and the grass–shrub–tree boundary, where C-CAP maps forest over woody cover that the 2022 lidar measures under 5 m (5.9 ha on Dutch, 8.2 ha on Patience).
- **Condition** rests on summer NAIP, whose calibration differs by year; that is why each crown is compared with similar crowns in the same year.
- **Change** uses 2011 lidar at ~2.3 returns/m², so it works on 2 m cells and 2 m height steps; small or slow changes are not resolved.
- **Ground under the tallest trees** is well sampled: within 2 m of the 25 tallest treetops there are a median 76 (Dutch) and 44 (Patience) ground returns, and the ground model sits within 0.10 m (Dutch) and 0.05 m (Patience) of them on median, 0.26 m at most. Trees within about 0.2 m of each other are effectively tied: Dutch #1 and #2 differ by 0.07 m, and Patience #1–#3 lie within 0.22 m.
- **Negative growth.** 8.7% of Dutch trees and 3.4% of Patience trees with a 2011 measurement read more than 1 m lower in 2022. Of those that dropped more than 2 m, 94% (Dutch) and 89% (Patience) had taller canopy over the same crown in 2011, so read a negative value as canopy lost at that spot (a broken top, or a taller neighbour since gone), not a shrinking tree.
- **Dutch canopy loss** (8.6 ha) is structure lost in leaf-off lidar while the same cells stay green in summer imagery; 75% of it is thicket now and 94% had leaf-on canopy ≥ 2 m in 2014. That fits canopy collapsing under vines, but needs a field check.

## Worth checking in the field

- Dutch: the 2011–2022 canopy loss areas (gain/loss polygons in the change zip).
- Dutch: the 27 dead/dying crowns, most with conifer-like structure.
- Trees flagged STEEP: which ground reference is right.
- Mixed/uncertain leaf type (135 on Dutch, 773 on Patience).

## Against the first tallest-tree list

The #1 trees are the same trees: Dutch 25.24 → 25.34 m and Patience 25.64 → 25.56 m, re-measured on the aligned 2022 ground. The first list counted some crowns more than once (two tops of one tree): its 171 Dutch entries ≥ 20 m fall on 134 trees, and its 276 Patience entries on 154. The tables here count each tree once (137 and 164 trees ≥ 20 m), and their top-25 lists replace it.
