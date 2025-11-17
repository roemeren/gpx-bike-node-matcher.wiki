# 🚲 Understanding OSM Bike Node Network Data (Overpass vs Osmium)

This page summarizes how the Belgian/Dutch regional cycling node network ("rcn") is represented in OpenStreetMap, how to explore it using Overpass API/Turbo, and how to extract it reliably at scale using osmium + Geofabrik extracts.

The goal is to make the structure of the data clear and to show the strengths and limitations of both tools.

## 🔎 Overpass API (interactive exploration)

Overpass is perfect for understanding OSM’s data model. You can inspect:

- network relations (the node networks themselves)
- route relations (individual node-to-node segments)
- member ways (actual road segments)
- node features with their rcn_ref tags

A simple [Overpass Turbo](https://overpass-turbo.eu/?template=key-value&key=network&value=rcn) query to find rcn route relations (source: [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Tag:network%3Drcn)):

```
[out:json][timeout:25];
// gather results
relation["network"="rcn"]({{bbox}});
// print results
out geom;
```

Running this in an area near Boortmeerbeek gives results like this:

<img width="1432" height="818" alt="image" src="https://github.com/user-attachments/assets/3e0a5914-511f-4f63-8058-1e9cffa04134" />

Let's zoom into one example:

### Example: Segment between nodes 54 and 77

- Relation [2324938](https://www.openstreetmap.org/relation/2324938) → the bike segment connecting node 54 to node 77
- Nodes [2015801799](https://www.openstreetmap.org/node/2015801799) and [267232402](https://www.openstreetmap.org/node/267232402) → the actual OSM nodes tagged with rcn_ref=54 and rcn_ref=77
- This segment belongs to two regional networks, represented by relations:
    - [207888](https://www.openstreetmap.org/relation/207888) – "KZ Kempen Zuid"
    - [1729060](https://www.openstreetmap.org/relation/1729060) – "DL Groene Gordel Dijleland"

By clicking the objects in Overpass Turbo, you can inspect:

### Relation (route) attributes

- `network=rcn`
- `ref=54-77` (segment label)
- `route=bicycle`
- `type=route`
- list of member ways (the small road pieces forming the segment)

### Node attributes

- must include `rcn_ref=<node_number>`

### Member ways

- contain road-level details: surface=*, highway=*, etc.
- useful for enriching the segment geometry with surface/paving info

### When to use Overpass

Overpass gives an excellent conceptual view, but is **not suitable for large-scale extraction** (rate limits, server limits, and slow for full-country datasets).

## 🛠️ Osmium (automated, large-scale extraction)

For large workflows you should use:
- **Geofabrik extracts** → downloadable .osm.pbf files
- **Osmium Tool** → fast, scriptable filtering of the data

This allows you to build reproducible pipelines independent of Overpass.

A typical extraction of **rcn route relations** looks like:

```bash
osmium tags-filter belgium-latest.osm.pbf r/network=rcn -o rcn_relations.osm.pbf
```

This keeps **only** the OSM relations tagged `network=rcn`.

However:
GIS formats like GeoJSON, GPKG, or Shapefiles have **no concept of "relation membership"**.
If you convert relations with ogr2ogr or osmium export, the list of member ways is lost.

This is why extracting the **raw relation structure** is essential.

### Extracting the raw OSM relations (with member info)

```bash
osmium cat rcn_relations.osm.pbf -t relation -f xml -o rcn_relations_raw.xml
```

This produces a minimal XML file containing exactly the relation elements, including:
- relation ID
- all member `<member type="way" ref="...">` and `<member type="node" ref="...">`
- all tags

Nothing else.

### Example: relation 2324938 (segment 54–77)

```xml
<relation id="207888" version="196" timestamp="2025-09-27T12:45:44Z">
  ...
  <member type="node" ref="2015801799" role=""/>
  ...
  <member type="relation" ref="2324938" role="connection"/>
  ...
  <tag k="name" v="Fietsroutenetwerk B Kempen Zuid"/>
  <tag k="network" v="rcn"/>
  <tag k="network:name" v="Kempen"/>
  <tag k="network:type" v="node_network"/>
  <tag k="operator" v="Toerisme Provincie Antwerpen"/>
  <tag k="ref" v="KZ"/>
  <tag k="type" v="network"/>
</relation>
```

```xml
<relation id="1729060" version="324" timestamp="2024-12-13T17:35:52Z">
  ...
  <member type="node" ref="267232402" role=""/>
  ...
  <member type="relation" ref="2324938" role="connection"/>
  ...
  <tag k="name" v="Fietsroutenetwerk B Groene Gordel Dijleland"/>
  <tag k="network" v="rcn"/>
  <tag k="network:type" v="node_network"/>
  <tag k="operator" v="Toerisme Vlaams-Brabant"/>
  <tag k="ref" v="DL"/>
  <tag k="route" v="bicycle"/>
  <tag k="type" v="network"/>
</relation>
```

This shows the hierarchical structure:
**regional network → segment relation → member ways → nodes**

## 🧩 Combining Osmium + GIS layers + Python

You typically extract three GIS layers from the PBF using GDAL:
- **multilinestrings** → assembled network segments (route geometry)
- **lines** → raw OSM ways (street-level geometry, useful for attributes like surface)
- **points** → the `rcn_ref` node features

Then you extract the raw relations using `osmium cat -f xml`.

In Python you can now combine:
- multilinestring geometry (segment-level)
- way geometry and attributes (street-level)
- rcn nodes
- raw XML relation membership (for linking everything together)

This gives you a fully enriched, structured data model of the bike node network that neither Overpass nor GDAL alone can provide.

## ✅ Summary
**Overpass Turbo**

Great for:
- interactive exploration
- understanding the OSM data model
- inspecting relations, members, tags, and nodes

Not ideal for:
- large-scale extraction and pipelines

**Osmium**

Great for:
- fast filtering of country-level or regional extracts
- reproducible processing of large datasets
- preserving raw OSM relation/member structure

Not ideal for:
- producing ready-made GIS network layers without postprocessing
(because relation membership is lost in GIS formats)

**Best practice**

1. Use `osmium tags-filter` to extract relations, nodes, and ways
2. Use `osmium cat -t relation -f xml` to preserve relation membership
3. Convert geometries with GDAL (`multilinestrings`, `lines`, `points`)
4. Combine everything in Python to reconstruct the full bike node network model