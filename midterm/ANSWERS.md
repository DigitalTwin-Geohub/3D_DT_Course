# Midterm Assignment – Answer Sheet

**Student name:** Soya Mol (s3501124)
**Date:** 16 December 2026

**Case in one line:** a 3D digital twin that shows a regional crisis team which hospital emergency departments (SEH) in the Dutch Achterhoek stop working during a 200 mm / 48 h rainfall event, who then loses access to emergency care within the national 45-minute norm, and which roads must be kept open.



### Example 1: 3D Amsterdam / Netherlands3D (municipal urban digital twin)

**Link for access:** [https://3d.amsterdam.nl](https://3d.amsterdam.nl) (national version: [https://netherlands3d.eu/twin/](https://netherlands3d.eu/twin/); open-source code: [https://github.com/Netherlands3D](https://github.com/Netherlands3D))

|Question|Answer|
|-|-|
|What is the goal of the Digital Twin?|Give civil servants, developers and residents one shared 3D view of the city, so that plans for the physical living environment can be discussed and checked. It started as 3D Amsterdam and is now scaled up with Utrecht and other public bodies as Netherlands3D, a platform that every Dutch municipality can use for free.|
|What questions can it answer?|What will a planned building look like in its surroundings, and does it cast shadow on a park at 15:00 (sun study)? What can you see from a given window (visibility)? Where are cables and pipes underground? How do crowds or traffic move in a street? Users can also drag-and-drop their own CSV or 3D model to answer their own question.|
|What is positive?|Open source and reusable by other municipalities; runs in the browser; combines above-ground and below-ground data; uses national open data (BAG, BGT, AHN, 3DBAG), so it stays up to date with the national registers; good for participation because residents need no GIS skills.|
|What would you have done differently?|It is mostly a static 3D city model with analysis tools: live sensor data and decision-oriented indicators (KPIs) are limited, so it is closer to a "3D viewer" than a twin. Crisis and resilience use cases (flooding, failure of vital infrastructure) are not built in. The Unity WebGL client is heavy on older laptops and phones; a lighter, standards-based client (3D Tiles in CesiumJS) and published OGC services would make reuse easier.|
|Who are the target audience and stakeholders?|Municipal planners and policy advisors (main users), project developers and architects, residents in participation processes, councillors; partners: other municipalities, provinces, Kadaster/PDOK, TU Delft (3DBAG).|
|How are outcomes measured?|Success is mainly measured by adoption (number of municipalities using Netherlands3D, active users, projects discussed in 3D) and by qualitative feedback in participation processes. This is a weakness: the value for decisions is not measured.|

### Example 2: CReDo – Climate Resilience Demonstrator (UK, connected infrastructure twin)

**Link for access:** [https://digitaltwinhub.co.uk/climate-resilience-demonstrator-credo/visualisation/](https://digitaltwinhub.co.uk/climate-resilience-demonstrator-credo/visualisation/) (public visualisation with synthetic data)

|Question|Answer|
|-|-|
|What is the goal of the Digital Twin?|Show how connecting data from different infrastructure operators improves resilience to extreme weather. CReDo focuses on flooding and its effect on energy, water and telecom networks, and on the cascade between them (a flooded substation can switch off a water pumping station or a telephone exchange). It was built by the UK National Digital Twin programme with Anglian Water, BT and UK Power Networks.|
|What questions can it answer?|Which assets are flooded in a given climate scenario? Which other assets fail because they depend on a flooded asset (e.g. lose power)? How many assets and customers are affected? Which interventions (e.g. flood protection at one substation) reduce the cascade most?|
|What is positive?|It models interdependencies across sectors, which is exactly what crisis managers lack; it uses an Information Management Framework so that sensitive operator data can be shared securely; flood simulations for climate scenarios are combined with real network data; later phases added economic cost-benefit analysis.|
|What would you have done differently?|The public version uses synthetic data, so outsiders cannot check results. The view is 2D/2.5D and asset-centred: people, travel times and access to services such as hospitals are not part of it. I would add the social layer (who loses which service) and publish results through open OGC services so that safety regions can reuse them.|
|Who are the target audience and stakeholders?|Infrastructure owners and operators (power, water, telecom), regulators (Ofgem, Ofwat), government (National Digital Twin programme), climate-adaptation planners; indirectly the customers who depend on the services.|
|How are outcomes measured?|By the number of assets that fail directly and through cascades per scenario, the number of customers or services affected, and (in phase 2) the economic costs and benefits of interventions.|

**What I take from both:** Netherlands3D shows how a twin built on Dutch open data and open standards can be reused nationally; CReDo shows that the real value for resilience lies in interdependencies (hazard → asset → dependent service). My twin combines both: Dutch open 3D data and standards, plus a cascade from flood → road / power → hospital → people.



## 1\. Decision Making

### 1.1 Study case

**Study case:** *Flood-proof emergency care in the Achterhoek.* Area of interest (AOI): the Dutch part of the **Berkel and Oude IJssel catchments** (Achterhoek, province of Gelderland), with a 15 km buffer so that patients can be routed to hospitals just outside the area. The AOI contains three hospital locations with an emergency department (SEH): **Slingeland Ziekenhuis (Doetinchem)** and **Streekziekenhuis Koningin Beatrix (SKB, Winterswijk)**, both part of Santiz, and **Gelre ziekenhuizen Zutphen**. Neighbouring SEHs outside the AOI (e.g. Arnhem, Apeldoorn, Deventer, Hengelo, Enschede) are included as alternative destinations.

**Why this area (motivation):**

1. **Real hazard, real data.** In 2021 an extreme 48-hour rainfall event caused deadly floods just south and east of this region. Since then the Dutch government has run "bovenregionale stresstesten" for a 200 mm / 48 h event, focused on vital infrastructure, and Deltares published a national water picture in October 2025 (Deltares, 2025). The water board Rijn en IJssel (WRIJ) produced a 200 mm / 48 h map for exactly these catchments.
2. **A fragile emergency-care network.** The Achterhoek is rural with few SEHs. The RIVM uses a 45-minute norm (call → ambulance at patient → arrival at the nearest SEH; RIVM, 2024). Winterswijk has been listed as a "sensitive" hospital for this norm, and the SEH in Zutphen was reduced to daytime opening (08:00–21:00) in 2023. Losing one more SEH because of water, a cut access road or a power failure therefore matters directly.
3. **Builds on my internship** (Deltares, DLR-PI, ITC) on flood impacts on hospitals in these catchments. In this course I limit the scope to the **Netherlands only** (no cross-border routing).

**What is your Digital Twin goal?**

Support the **GHOR (medical branch) of Veiligheidsregio Noord- en Oost-Gelderland (VNOG)** in preparing for and responding to a large-scale rainfall event, by showing in 3D and with clear indicators **which SEHs lose their function, why (site flooding, access roads, power), who loses timely access to emergency care, and which roads and assets should be protected first**. In planning mode the twin works with pre-computed scenarios; in event mode it links rainfall (KNMI) and live road closures (NDW) to the nearest scenario.

**What questions can your Digital Twin answer?**

|#|Question (user's words)|Decision it supports|
|-|-|-|
|Q1|Which of the three SEHs stops working in a 200 mm / 48 h event, and is the cause water on the site, flooded access roads or loss of power?|Which hospital needs pumps / sandbags / extra generator fuel; activate the hospital's continuity plan|
|Q2|How many residents (and how many aged 65+) can no longer reach a working SEH within 45 minutes, and where do they live?|Where to pre-position extra ambulances or a temporary emergency post|
|Q3|Which road segments are critical for ED access, i.e. would add the most minutes for the most people if they close?|Which roads the road authority and water board keep open first (temporary dams, traffic management)|
|Q4|How robust is the answer if the road-closure depth, the failure thresholds or the backup-power duration are different?|How much confidence to put in Q1–Q3; where to collect better data|
|Q5|During an event: how much rain has already fallen compared with the scenario, and are real closures (NDW) hitting the critical roads?|When to scale up (e.g. GRIP level) and which scenario plan to use|

### 1.2 Who are your target audience and stakeholders?

|Stakeholder|Who are they?|What would make them happy?|What do they demand from a Digital Twin?|Geoinformation literacy (low / medium / high)|Domain knowledge of the theme (low / medium / high)|
|-|-|-|-|-|-|
|**GHOR advisor / crisis coordinator, VNOG** (primary user)|Plans and coordinates medical care in a crisis for the Achterhoek and North-Veluwe; prepares continuity plans with hospitals and ambulance service|A one-screen answer to "which hospital, why, how many people, which roads" that they can show in a crisis meeting|Clear status per hospital, numbers with ranges, export to PDF/CSV, works in a browser, no installation|**Medium** – reads maps and dashboards daily, does not run GIS analyses|**High** – knows acute-care chain, 45-min norm, GRIP|
|**Regional ambulance service (RAV) Noord- en Oost-Gelderland**|Operates ambulance posts and dispatch (via Meldkamer Oost-Nederland, Apeldoorn)|Knowing in advance where response times will exceed the norm|Travel-time maps per post, road status, ability to load layers in own planning tools (OGC API)|**Medium-high** – uses routing and dispatch systems|**High** on ambulance logistics, **medium** on flooding|
|**Hospital crisis coordinators** (Santiz: Slingeland, SKB; Gelre Zutphen)|Responsible for business continuity of the hospital|Knowing if and when the site, entrances or power supply are at risk|Building-level 3D view of the campus and access roads; water depth at entrances; outage duration vs. generator autonomy|**Low-medium**|**High** on hospital operations, **low** on hydrology|
|**Waterschap Rijn en IJssel (WRIJ)**|Water board; made the 200 mm / 48 h stress-test map|Their stress-test results used in decisions; feedback on where impacts are largest|Correct use of the flood map, transparency on thresholds, results back to them|**High**|**High** on water, **low** on care|
|**Grid operator Liander (and TenneT)**|Operates electricity distribution / transmission|Early knowledge of which stations matter for hospitals|List of stations that power the SEHs and are wet, with depth and duration|**High**|**High** on grid, **low** on care|
|**Municipalities** (Doetinchem, Winterswijk, Zutphen, Berkelland, …) and **road authorities** (province, Rijkswaterstaat)|Responsible for local roads, evacuation and residents|A ranked list of roads to keep open|Critical-road list and map, with the number of people affected|**Medium**|**Medium**|
|**ROAZ / regional acute-care network**|Agreements on acute-care capacity between hospitals and ambulance services|Insight into extra load on neighbouring hospitals|Extra patients per receiving SEH|**Low-medium**|**High**|
|**Residents, especially elderly and people without a car** (indirect)|People who need emergency care|Being reached in time|Not direct users; they benefit through the decisions above (privacy: only aggregated 100 m data)|Low|Low|

### 1.3 Summary of the user requirements: what are the expected outcomes and measurements?

What the users (mainly the GHOR advisor) expect to see and get:

1. **A status per hospital** (open / at risk / fails) **with the reason** (site depth, share of access roads closed, power outage longer than backup).
2. **The number and location of people** who lose access to emergency care within the 45-minute norm, with the vulnerable group (65+) shown separately.
3. **A ranked list of critical roads** to keep open, with "minutes × people" as the explanation.
4. **Uncertainty:** a range for every number, because thresholds such as "a road closes at 50 cm of water" are assumptions.
5. **A 3D view they recognise:** the hospital campus, the river and the flooded streets around it, so that the situation can be explained to a mayor in a crisis meeting.
6. **Event mode:** a simple signal "how close are we to the scenario?" based on live rain and real closures.



### 1.4 How will you measure these outcomes? 

### All indicators are computed per scenario (threshold combination × flood map), stored with a timestamp, and shown as *value (min–max over all threshold combinations)*.

|Indicator name|Description|Unit of measurement|Frequency|
|-|-|-|-|
|**I1 Functional EDs**|Number of the 3 AOI SEH locations that meet all three conditions: max. water depth on the campus < 0.50 m, < 50 % of road length within 500 m of the hospital closed, and the nearest substation either dry or wet for a shorter time than the hospital's backup power. Reported with the reason code per hospital.|count (0–3) + reason|Per scenario run; recomputed within 15 min of new input in event mode; scenario library refreshed yearly (new stress test / data release)|
|**I2 Population beyond the 45-min norm**|Residents in CBS 100 m cells whose modelled ambulance chain time (3 min dispatch + drive nearest post → patient + 5 min loading + drive → nearest *working* SEH; RIVM method) exceeds 45 minutes.|persons and % of AOI population|Per scenario run; event mode every 15 min|
|**I3 Extra ambulance chain time**|Population-weighted mean increase of the chain time compared with the dry baseline.|minutes|Per scenario run|
|**I4 Access-road closure per hospital**|Share of road length within 500 m of each SEH with water ≥ closure depth (0.25 m default).|% of road length per hospital|Per scenario run; event mode every 15 min (with NDW closures)|
|**I5 Critical road segments**|Number of road segments whose closure (one at a time) adds ≥ 10 minutes for ≥ 1,000 residents; delivered as a top-10 list with Δminutes × persons.|count + ranked list|Per scenario run (planning); reviewed yearly|
|**I6 Power-dependent hospitals at risk**|Number of SEHs whose supplying substation has ≥ 0.30 m water for longer than 24 h (typical backup autonomy, tested 0 / 24 / 72 h). Uses the inundation-duration map.|count of hospitals|Per scenario run|
|**I7 Vulnerable residents beyond the norm**|As I2, but only residents aged 65+ (CBS 100 m attribute).|persons|Per scenario run|
|**I8 Event proximity** (event mode)|KNMI radar 48 h rainfall accumulation averaged over the AOI, as a share of the 200 mm scenario, plus the number of NDW-reported closures on I5 critical roads.|% of 200 mm; count|Every 15 min during an event|

### 

### 1.5 Requirements traced to functionalities (backwards from the user question)



|User need (1.3)|Indicator|Functionality in the twin|Priority|
|-|-|-|-|
|1 Status per hospital with reason|I1, I4, I6|Hospital status table + 3D campus coloured by status; click → water depth at campus, % access roads closed, power status|**M**|
|2 People losing access|I2, I3, I7|100 m grid layer "chain time" (green < 45 min, red > 45 min, grey = no access); KPI cards|**M**|
|3 Roads to keep open|I5|Critical-road layer (orange, thickness = people affected) + ranked list|**M**|
|4 Uncertainty|all (ranges)|Threshold sliders (closure depth, site depth, access share, backup hours); KPI shows value and min–max band|**S**|
|5 Recognisable 3D view|–|3D Tiles buildings (LoD1.2, LoD2.2 at hospitals) on AHN terrain with water surface; buildings with water at ground level highlighted|**M**|
|6 Event mode|I8|KNMI rainfall curve vs. 200 mm line; NDW closures overlay; "nearest scenario" label|**S**|
|7 Take-away and reuse|–|CSV + PDF export; **OGC API – Features** endpoint and **3D Tiles** URL for partners' GIS|**M** (service) / **S** (PDF)|
|– (night situation)|I1, I2|Toggle "day / night" (Zutphen SEH not open at night)|**C**|
|– (what-if by others)|–|OGC API – Processes to run a threshold combination on request|**C**|



## 2\. Collection and Interactions

### 2.1 Data needs

All data are for the Netherlands; coordinate reference system for processing is **EPSG:28992 (RD New)**, height NAP. "Share?" = may the data (or derived data) be placed in my public GitHub repository.

|Data needed|Purpose in the Digital Twin|Available? (yes / no / partly)|Open source or proprietary|Source and link|How you will collect or access it|Format|Licence · Share?|
|-|-|-|-|-|-|-|-|
|**3DBAG** buildings|3D buildings (LoD1.2 all, LoD2.2 hospitals); ground height per building to judge wet ground floors|Yes|Open|TU Delft 3D geoinformation / 3DGI – [https://3dbag.nl](https://3dbag.nl)|Tile download for AOI tiles; API|CityJSON 2.0, GeoPackage|CC BY 4.0 · **Yes** (attribution)|
|**AHN4 DTM 0.5 m** (AHN5 where available)|Terrain for 3D view; water surface = DTM + depth; ground level at entrances|Yes|Open|Rijkswaterstaat/waterboards via PDOK – [https://www.ahn.nl](https://www.ahn.nl)|PDOK WCS / ATOM download, clip to AOI, resample to 2 m for the web|GeoTIFF (COG)|CC0 · **Yes**|
|**BAG** (buildings, addresses)|Hospital buildings, campus footprint, address of hospitals and posts|Yes|Open|Kadaster via PDOK – [https://api.pdok.nl](https://api.pdok.nl)|OGC API – Features (bbox query)|GeoJSON / GPKG|CC0 · **Yes**|
|**BGT** (large-scale topography)|Road surfaces and campus boundaries, water bodies for visual context|Yes|Open|PDOK – [https://api.pdok.nl/lv/bgt/](https://api.pdok.nl/lv/bgt/)|OGC API – Features|GeoJSON / GPKG|CC0 · **Yes**|
|**NWB Wegen** (national road database)|Routable road network (with OSM for missing links)|Yes|Open|Rijkswaterstaat via PDOK|Download, build graph|GPKG / SHP|CC0 · **Yes**|
|**OpenStreetMap**|Road attributes (one-way, class), ambulance stations, substations|Yes|Open|[https://www.openstreetmap.org](https://www.openstreetmap.org) (Overpass API)|Overpass query for AOI + buffer|JSON → GPKG|ODbL · **Yes** (share-alike)|
|**Road speeds**|Free-flow travel time per segment|Yes|Open|NDW maximum-speed map / average speeds – [https://www.ndw.nu](https://www.ndw.nu)|Open data portal download|SHP / CSV|NDW open data · **Yes** (derived)|
|**200 mm / 48 h water depth + inundation duration** (bovenregionale stresstest)|Hazard: depth on roads, campus, substations; duration for power outage|Yes, from Delatres (via internship)|Open (published layers)|Klimaateffectatlas / Nationaal Georegister – [https://www.klimaateffectatlas.nl](https://www.klimaateffectatlas.nl); Deltares (2025)|WMS for display, WCS / GeoTIFF download for analysis|GeoTIFF, WMS/WCS|Public domain (per published layer – check per region) · **Yes** if public|
|**WRIJ GPRW 200 mm / 48 h map** (5–50 m grids)|Higher-resolution hazard for the AOI (preferred if allowed)|Yes from Delatres (via internship)|**Proprietary / restricted**|Waterschap Rijn en IJssel (through Deltares internship)|Local copy only|GeoTIFF|Not open · **No** – raw raster stays out of GitHub; only aggregated indicators shared after permission|
|**SEH hospital list**|Which hospital locations have an SEH, opening hours|Yes|Open (public report)|RIVM bereikbaarheidsanalyse SEH (RIVM, 2024; yearly)|Table from report, geocoded with BAG addresses|CSV → GPKG|Public document · **Yes** (my geocoded table)|
|**Ambulance posts**|Start points of the ambulance chain|Partly|Open (OSM) + checked against RAV website|OSM `emergency=ambulance\_station`; RAV public pages|Overpass + manual check|GPKG|ODbL · **Yes**|
|**Electricity assets** (substations / MV stations)|Power dependency of hospitals|Partly|Open|Liander open data (CC BY 4.0); TenneT high-voltage assets (public domain); OSM `power=substation`|Download + link each SEH to nearest station (assumption, documented)|SHP / GPKG|CC BY 4.0 / PD / ODbL · **Yes** (location only, no network topology)|
|**Hospital backup-power autonomy**|Threshold in the power rule (I6)|No|Proprietary (hospital)|Hospital facility managers|Scenario values 0 / 24 / 72 h; ask hospitals via GHOR|–|– · Only scenario values shared|
|**CBS 100 m population** (incl. 65+)|Demand: who needs care, where|Yes|Open|CBS via PDOK OGC API – [https://api.pdok.nl/cbs/vierkantstatistieken100m/ogc/v1](https://api.pdok.nl/cbs/vierkantstatistieken100m/ogc/v1)|OGC API – Features|GeoJSON / GPKG|CC BY 4.0 · **Yes** (already aggregated; cells < 5 inhabitants are suppressed by CBS)|
|**KNMI radar rainfall** (5-min, gauge-adjusted)|**Dynamic:** event mode, rain so far vs. scenario (I8)|Yes|Open|KNMI Data Platform – [https://dataplatform.knmi.nl](https://dataplatform.knmi.nl)|Open Data API (free API key), every 15 min|HDF5|CC BY 4.0 · **Yes**|
|**NDW road closures / speeds**|**Dynamic:** real closures on critical roads (I8)|Yes|Open|NDW open data portal – [https://opendata.ndw.nu](https://opendata.ndw.nu)|Poll DATEX II feed every 15 min|XML (DATEX II)|NDW open data · **Yes** (derived)|
|**Catchment boundaries**|AOI definition|Yes|Open|WRIJ / HydroBASINS|Download|GPKG|Open · **Yes**|

**Intellectual property and sharing:** everything in the repository will be open data (CC0, CC BY 4.0 or ODbL) with attribution in `final/data/README.md`. The WRIJ map is the only restricted dataset: it will not be committed; the public stress-test layers are used as the default so that anybody can reproduce the twin. Population is only used at the 100 m aggregate level (no personal data).



## 3\. Process and Analysis

### 3.1 How can the data interact with each other?

The data are linked by **location** (all in EPSG:28992) and by **identifiers**:

* **Hazard → assets:** the water-depth raster is sampled on every road segment (every 10 m), on each hospital campus polygon (BAG/BGT), at each substation and at the ground level of each 3DBAG building (3DBAG ground height vs. DTM + depth). The duration raster tells how long the substation stays wet.
* **Assets → network:** road segments get a flooded travel time (closed if depth ≥ closure threshold, slowed below it, following a depth–speed curve; Pregnolato et al., 2017). Hospitals and ambulance posts are snapped to the nearest road node.
* **Dependencies (cascade):** substation (power) → hospital; access roads → hospital; hospital status → which destinations are allowed in the routing. This is the CReDo-style interdependency layer (Gebhard et al., 2024; Brucherseifer et al., 2021).
* **Network → people:** CBS 100 m cells are snapped to the network; the ambulance chain time is computed from the nearest post to the cell and from the cell to the nearest working SEH.
* **Static ↔ dynamic:** KNMI radar gives the observed rainfall total over the AOI; it is matched to the closest pre-computed scenario. NDW closures (DATEX II, with road location) are matched to road segments by geometry and compared with the critical roads.
* **Results → 3D:** indicators are written back as attributes on hospitals, road segments, 100 m cells and buildings (CityJSON attributes), which drive the colours in the 3D view.

### 3.2 How can you process the data?

1. **Prepare (once per data release):** download AOI tiles; reproject; clip to AOI + 15 km; validate 3D buildings with validity and repair/skip invalid ones; build a routable graph (NWB + OSM attributes), remove disconnected parts; geocode SEHs and posts.
2. **Hazard sampling:** zonal statistics of depth and duration for campus polygons and 500 m access-road buffers; point sampling every 10 m along roads; building ground-floor test.
3. **Scenario engine:** for every threshold combination (closure 0.10 / 0.25 / 0.30 m × site 0.20–0.50 m × access 30–70 % × backup 0 / 24 / 72 h): apply the hospital rule, run shortest paths (Dijkstra, igraph) from posts and to working SEHs, compute I1–I7. Store results in PostGIS. Cross-check one scenario with **RA2CE** (Deltares' open network-criticality tool).
4. **Critical roads:** remove one flooded-critical candidate segment at a time and record Δminutes × persons (I5).
5. **Uncertainty:** report min / median / max over all combinations (later Sobol' sensitivity if time allows).
6. **3D content:** add status attributes to CityJSON; convert to **3D Tiles** with *tyler* (fallback *py3dtiles*); make a water surface from DTM + depth as a terrain-draped layer.
7. **Event job (every 15 min):** fetch KNMI radar, accumulate 48 h rainfall over the AOI, fetch NDW closures, compute I8, select scenario, write to PostGIS.
8. **Publish:** pygeoapi serves PostGIS tables as OGC API – Features; 3D Tiles are hosted as static files; the CesiumJS app reads both.

### 3.3 Flowchart

Attached in figure section

*Figure 1 – Methodology flowchart.*

### 3.4 Methods and tools

|Step|Method|Tool|Why this choice?|
|-|-|-|-|
|Data download|API queries by bounding box|Python `requests`, OWSLib, PDOK OGC API|Reproducible; no manual clicking; PDOK is moving from WFS to OGC API|
|3D buildings|Use 3DBAG LoD1.2 / LoD2.2 (automatically reconstructed from BAG + AHN; Peters et al., 2022)|cjio, val3dity|Nation-wide, open, validated; no need to reconstruct myself|
|Terrain + water surface|DTM + depth raster, resampled|rasterio, GDAL (COG)|Simple and fast for the web; keeps NAP heights consistent|
|Hazard on assets|Zonal statistics, line sampling every 10 m|geopandas, rasterio, exactextract|Robust for thin roads and small campuses|
|Road disruption|Closure threshold + depth–speed function|own Python |Easy |
|Routing|Dijkstra shortest paths on directed graph|python-igraph (cross-check: RA2CE)|Fast enough for 10⁴–10⁵ cells × few destinations; RA2CE is the Deltares standard|
|Hospital failure (cascade)|Rule: site OR access OR power|own Python|Transparent for users; thresholds visible as sliders|
|Uncertainty|Full factorial threshold combinations → ranges|numpy / pandas|Simple, explainable to non-experts|
|Storage|Spatial database|PostgreSQL + PostGIS|One source of truth for indicators and services|
|3D streaming|OGC 3D Tiles 1.1|tyler (fallback py3dtiles)|Open OGC standard, streams large models in the browser|
|Service|OGC API – Features (+ Processes as should-have)|pygeoapi|OGC-certified reference implementation, Python, OpenAPI docs|
|Visualisation|3D web globe + dashboard|CesiumJS (+ Chart.js)|Open source, native 3D Tiles and OGC layers, runs on any laptop|
|Dynamic data|Scheduled job|GitHub Actions / cron|Free, logs every run, reproducible|

### 3.5 Architecture (data, storage, processing, services, UI)

!\[System architecture: consumed sources, processing, storage, analysis, provided services and user interface](figures/architecture.png)

*Figure 2 – Architecture (source:* [*`figures/architecture.svg`*](figures/architecture.svg)*).*

**Services consumed:** PDOK OGC API – Features (BAG, BGT, CBS 100 m, NWB), PDOK WCS/ATOM (AHN), WMS/WCS of the stress-test layers, 3DBAG download/API (CityJSON), KNMI Open Data API, NDW open data (DATEX II), Overpass API (OSM).

**Services provided (so that others can use the twin):**

1. **OGC API – Features** (pygeoapi) with collections `hospital\_status`, `access\_cells` (100 m grid with chain times), `critical\_roads` and `indicators`, output GeoJSON / CSV, with OpenAPI documentation → loadable in QGIS/ArcGIS by VNOG, RAV and WRIJ.
2. **OGC 3D Tiles 1.1** tileset of the buildings with flood attributes → loadable in CesiumJS, Netherlands3D or ArcGIS.
3. *(Should-have)* **OGC API – Processes** endpoint `run\_scenario` to compute indicators for a user-chosen threshold set.

**Standards used:** CityJSON 2.0 (OGC community standard), OGC 3D Tiles 1.1, OGC API – Features Part 1, OGC API – Processes, WMS/WCS, GeoTIFF/COG, DATEX II, EPSG:28992 + NAP.

**Design choices justified against an alternative:**

|Component|Chosen|Alternative considered|Why the choice|
|-|-|-|-|
|Web 3D client|**CesiumJS**|Netherlands3D (Unity WebGL)|Netherlands3D is made for Dutch municipalities, but adding a custom dashboard and live data needs Unity/C# builds and heavy WebGL downloads; CesiumJS is JavaScript, light, and reads 3D Tiles + OGC layers natively|
|Feature service|**OGC API – Features (pygeoapi)**|WFS 2.0 (GeoServer)|REST/JSON is easier for web clients and is the direction PDOK takes; pygeoapi is small and Python-based like my processing. WFS remains possible because pygeoapi output can be read by QGIS too|
|3D format for streaming|**3D Tiles**|I3S (Esri scene layers)|Both are OGC community standards; 3D Tiles has broader open-source tooling (tyler, py3dtiles, CesiumJS)|
|Storage|**PostGIS + CityJSON files**|3DCityDB|3DCityDB is ideal for large semantic city models, but my twin needs mainly network and indicator tables; buildings are used read-only from 3DBAG, so files are simpler|
|Routing|**igraph** (RA2CE as check)|pgRouting|Python keeps all logic in one place and fast for one-to-many; RA2CE adds credibility with Deltares users|
|Dynamic data|**Scenario matching**|Running a hydrodynamic model live (e.g. 3Di)|A live hydraulic model is out of scope for 9 weeks; matching observed rainfall to a pre-computed scenario library is a standard approach for decision support|

### 4\. Insights

### 4.1 UI mockup

!\[UI mock-up of the Achterhoek hospital-access flood twin with scenario controls, 3D view, KPI cards, hospital status, critical roads, event-mode rainfall curve and export buttons](figures/ui\_mockup.png)

*Figure 3 – UI mock-up (example values only, not results). Left: scenario and layer controls; centre: 3D view; right: indicators, hospital status and roads to keep open; bottom: event mode (KNMI + NDW) and export/share.*

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

1. **Planning mode (before an event).** The GHOR advisor opens the web app, selects the 200 mm / 48 h scenario and sees at once the three hospital cards (open / at risk / fails, with the reason). Clicking a hospital flies the 3D camera to the campus: wet buildings, flooded access roads and the substation are highlighted, with depth and duration in a pop-up.
2. **What-if.** With sliders the advisor changes the assumptions (e.g. "a road closes at 10 cm instead of 25 cm", "the generator lasts 72 h"). The KPI cards update and always show the range over all assumptions, so the advisor sees which conclusions are robust.
3. **Where are people cut off?** Switching on the 100 m layer shows cells beyond the 45-minute norm (red) and the 65+ layer. The "roads to keep open" list explains why: closing road X costs Y minutes for Z people. Clicking a list item zooms to that road in 3D.
4. **Event mode (during an event).** The rainfall curve from KNMI radar shows how much has fallen compared with 200 mm; live NDW closures appear on the map, and roads that are both closed and critical are flagged. The advisor uses this to decide when to activate the prepared measures.
5. **Share.** PDF briefing for the crisis team and a CSV; partners (RAV, WRIJ, municipalities) load the same layers in their own GIS via the OGC API link.

**What are the expected outcomes?**

* A **prepared list of measures per hospital** (e.g. temporary dam at access road X, extra generator fuel at hospital Y), agreed between , hospitals, WRIJ.
* **Pre-positioning plans for ambulances** in the areas where I2 shows people beyond the 45-minute norm.
* A **shared, transparent picture**: everybody looks at the same numbers and assumptions, which reduces discussion time in a crisis meeting.
* **Better data requests:** the uncertainty ranges show which unknown (e.g. backup autonomy, closure depth) matters most, so stakeholders know which data to collect.
* **Reusable open services** that other safety regions or the internship partners (Deltares, DLR) can apply elsewhere.



## 

