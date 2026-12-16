HINUNDAYAN HAZARD & EVACUATION WEBGIS — DASHBOARD EDITION
Design updated to match the supplied DRRM WebGIS dashboard reference.

FILES
- index.html / style.css / script.js: GitHub Pages version
- hinundayan_data.geojson / hinundayan_data.csv: spatial datasets
- CODEPEN_HTML.txt / CODEPEN_CSS.txt / CODEPEN_JS.txt: CodePen panels

FEATURES
- Dark left dashboard sidebar and full-height Leaflet map
- Live feature counts, search by barangay/site, barangay filter
- Independent toggles for evacuation facilities, flood indicators, landslide indicators, and screening point
- Popups with IDs, barangay, type, risk, coordinates, status and remarks
- Nearest potential facility calculation using straight-line (Haversine) distance
- OpenStreetMap and Esri World Imagery basemaps
- Mobile responsive layout

DATA COUNTS
Flood indicators: 15
Landslide indicators: 13
Unverified screening points: 1
Facility records: 17
Total features: 46

IMPORTANT
The nearest-facility tool measures straight-line distance, not road distance or travel time. It compares against non-proposed facility records only, but does not verify whether a site is open, safe, officially designated, or suitable. Confirm with Hinundayan MDRRMO.
Hazard records are point-based indicators, not mapped hazard polygons or precise boundaries. Low/Moderate remains a combined category. No standalone Moderate records were supplied.
Hubasan and Sagbok are High for both flood and landslide indicators. Cabulisan is High for landslide.

GITHUB PAGES
Upload/replace index.html, style.css, script.js, hinundayan_data.geojson and hinundayan_data.csv in the repository root. Enable Settings > Pages > Deploy from a branch > main > /(root).

CODEPEN
Paste CODEPEN_HTML.txt into HTML, CODEPEN_CSS.txt into CSS, and CODEPEN_JS.txt into JS. Leaflet CSS is linked in the HTML panel; add Leaflet JS CDN in CodePen Settings > JavaScript > External Scripts:
https://unpkg.com/leaflet@1.9.4/dist/leaflet.js
