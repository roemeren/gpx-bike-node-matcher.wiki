# 🚴‍♂️ How the GPX Track Matching Works

When you upload your ZIP of GPX rides, the app automatically detects where your recorded tracks overlap with the official bike node network.
The goal: find which network segments and nodes you actually rode.

## 🧩 1. Parsing GPX Tracks

Each GPX file is unzipped and parsed into line geometries representing your rides. Only valid tracks with coordinates and timestamps are kept.

`Track → LineString + MultiLineString (if multiple segments)`

## 🌀 2. Buffering the Tracks

To account for GPS inaccuracy and slightly off-road recordings, each track is surrounded by a **small buffer zone** (e.g. 20 m wide).
Anything inside this buffer is considered close enough to your ride.

## 🔍 3. Intersecting with the Bike Network

Each buffered track is compared to every bike network segment. If they intersect, we calculate how much of the segment lies inside your buffer.

**Overlap % = (intersection length / segment length)**

Segments with overlap ≥ threshold (e.g. 75%) are considered matched.


## 📍 4. Extracting Nodes

For each matched segment, the app extracts its start and end node IDs (`osm_id_from`, `osm_id_to`), giving the exact set of bike nodes you rode through.

## 📊 5. Generating Output

Finally, three GeoJSON layers are created and zipped for download:

| File                     | Description                             |
|---------------------------|------------------------------------------|
| `matched_segments.geojson` | Network parts you actually covered       |
| `matched_nodes.geojson`    | Bike nodes along your path               |
| `gpx_tracks.geojson`       | Processed and simplified version of your uploaded ride |

⚙️ Process Summary

| Step | Operation           | Purpose                   |
|------|----------------------|----------------------------|
| 1    | Parse GPX files      | Read ride data             |
| 2    | Simplify + buffer    | Tolerate GPS noise         |
| 3    | Spatial join         | Detect intersections       |
| 4    | Filter by overlap %  | Keep relevant network parts|
| 5    | Extract nodes        | Identify visited points    |
