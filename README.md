# Newark Warehouse Footprint Monitor

This application is created by PlanetSapling LLC for Urban Data Response. This is a tool featuring an interactive map of warehouse growth in Newark, NJ, from 2016 to 2026. It covers ZIP codes **07105, 07108, 07112 and 07114**, plus neighboring warehouses in Elizabeth (07201, 07206 and 07208).

Each warehouse is a building polygon with its name, address, size, release year and owner. Moving the year slider shows how the warehouse stock has grown.

## How to use the app

### Open it

Open `index.html` in a web browser. There is nothing to install. You need an internet connection for the basemap, fonts and map library.

### See growth over time

1. Start at **2016**. This is the baseline: every warehouse already standing by that year.
2. Drag the **year slider**, or press **← →**, to move one year at a time.
3. Press **Play** (or **Space**) to animate 2016 through 2026.

The map is cumulative, so each year shows everything up to that point:

- **Green:** new in the selected year
- **Orange:** already there in an earlier year

### Read the numbers

The **Year Stats** panel updates with the slider:

| Stat | Meaning |
|---|---|
| Footprints visible | Warehouses on the map up to the selected year |
| New this year | Warehouses added in the selected year |
| Total sqft | Combined footprint area of the visible warehouses |
| Avg footprint | Average footprint area |

Totals include every warehouse on the map, in both Newark and Elizabeth. If a search is active, they cover only the matching warehouses.

### Look up a warehouse

- **Click a polygon** to see its name, year, area, owner, address and the businesses at that location.
- **Click a name in the Footprints list** to zoom to that warehouse. The list shows up to 200 at a time, named warehouses first, then largest to smallest.

Details that are not available for a warehouse are left out of its popup.

### Find a company's or owner's warehouses

Type a company or owner name in the **search box**. The map, list and stats all filter to the matches. For example, search `Prologis` or `Port Authority`, then move the slider to see when those buildings appeared. Clear the box to return to the full map.

### Adjust the satellite image

Use the **Opacity** slider to fade the satellite image and make the polygons easier to see.

## Data sources

| Data | Source | How it is used |
|---|---|---|
| Warehouse polygons | [Microsoft Building Footprints](https://github.com/microsoft/USBuildingFootprints) (ODbL) | Building outlines, manually adjusted |
| Addresses and businesses | Google Maps API | Address and business details for each building |
| Ownership | [Regrid](https://regrid.com) parcel points | Points overlaid on the building polygons to assign owners |
| Basemap | Esri World Imagery and CARTO | Background map |

## Methodology for updating

Update in this order, because each step builds on the one before: **polygons → addresses → ownership → app**.

### 1. Update the warehouse polygons

1. Download the latest New Jersey file from Microsoft Building Footprints.
2. Clip it to the ZIP codes covered by the map.
3. Compare it with the current polygons to find new, changed or demolished buildings.
4. Keep the buildings that are warehouses or related industrial sites.
5. Check each new polygon against satellite imagery and adjust it by hand where needed: correct the outline, split joined buildings or merge pieces of the same building.
6. Set `year` to the release year in which the building first appears. Buildings from 2016 or earlier are set to `2016`.
7. Calculate `sqft` from the polygon in an equal-area projection (EPSG:5070). This matches the existing values.

If a building expands, replace its old polygon rather than adding a second one on top, so its area is counted once.

### 2. Update the addresses

1. Take a point inside each new or changed polygon.
2. Use the Google Maps API to get the address and the businesses at that point.
3. Check that each result belongs to the building and not to a neighbor.
4. Fill in `name`, `address`, `zip`, `type` and `places`. Store `zip` as five digits, such as `07105`.

### 3. Update ownership with Regrid

Ownership comes from laying Regrid parcel points over the building polygons.

1. **Export the Regrid parcel points** for all ZIP codes on the map. Include `lat`, `lon`, `owner`, `parcelnumb`, `ll_uuid` and `ll_last_refresh`.
2. **Load the points and polygons together** in GIS software or a script. Both use EPSG:4326.
3. **Run a spatial join** to find the Regrid points that fall inside each building polygon.
4. **Assign the owner:**

   | Regrid points in the polygon | What to do |
   |---|---|
   | One | Use that point's `owner` |
   | More than one, same owner | Use that owner once |
   | More than one, different owners | Keep each name, separated by ` · ` |
   | None | Find the parcel that contains the building and use its owner |

   The last case is normal. A Regrid point marks a parcel, so on a large site it may sit in a yard or parking lot beside the building.
5. **Update the `owner` field.** If Regrid has no match, keep the current value or leave it blank. The app works either way.
6. **Record the update date** in the [update log](#update-log).

To look up one building at a time, use Regrid's [point lookup](https://support.regrid.com/docs/parcel-api). For a full refresh, its [batch service](https://support.regrid.com/api/batch-api) accepts a list of points.

### 4. Update the app

1. Export the finished polygons as GeoJSON in EPSG:4326, using the fields listed below.
2. In `index.html`, replace the contents of `const FOOTPRINTS = …` with the new GeoJSON.
3. If you are adding a year, add it to the `ALL_YEARS` list and update the date range in the page header.
4. If the ZIP codes change, update them in the page header and the "Why Here" note.
5. Open the page, play the full timeline, click a few new warehouses and search for a new owner to confirm the update worked.

Keep Google and Regrid API keys out of `index.html`. Only the finished data belongs in the file.

### Data fields

| Field | Contents | Updated from |
|---|---|---|
| `year` | Release year; `2016` means 2016 or earlier | Step 1 |
| `sqft` | Footprint area in square feet | Step 1 |
| `name` | Building or business name | Step 2 |
| `address` | Street address | Step 2 |
| `zip` | Five-digit ZIP code | Step 2 |
| `type` | Building type, such as Cold Storage | Step 2 |
| `places` | Businesses at the location; the popup shows up to four | Step 2 |
| `owner` | Owner name | Step 3 |

## Update log

| Date | Polygons | Addresses | Ownership | Notes |
|---|---|---|---|---|
| | | | | |
