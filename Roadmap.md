# Roadmap

### 🚀 Near Term
- [ ] Extract reltags from relations (name, network:name, network:type, operator, ref)

### 🧭 Medium Term
- [ ] Filter by activity type (cycling/running)
- [ ] Improve OSM extraction (e.g. get more attributes for segments & nodes)
- [ ] Add activity icon in tooltip
- [ ] Add option to only process tracks for certain activities
- [ ] Add hiking node network matching for BE+NL
- [ ] Investigate incremental refresh of Geofabrik extracts using diff/change files (e.g. `.osc.gz`)
- [ ] Refactor UI part of Dash app

### 🧰 Technical To-Dos
- [ ] Refactor constants into config file or centralized script
- [ ] Add automated checks for data integrity
- [ ] Fix issue where ZIP files are sometimes processed before being fully uploaded
- [ ] Fix issue where resetting the map also resets the base layer & deactivates all the optional layers