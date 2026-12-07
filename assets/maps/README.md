# Map assets

`us-states.svg` is a static SVG generated from `states-10m.json` in the [`us-atlas` 3.0.1 package](https://cdn.jsdelivr.net/npm/us-atlas@3/states-10m.json), using its U.S. Census Bureau state-boundary data. The SVG contains the 50 states and District of Columbia; state shapes are projected with Albers USA.

`geo-projection.min.js` bundles `d3-geo` 3.1.2 and `d3-array` 3.2.5 to project the CSV-derived median city coordinates with the same Albers USA parameters as the state map. Third-party license texts are in `LICENSES.txt`.
