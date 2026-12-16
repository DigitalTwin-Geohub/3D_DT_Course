# Midterm Assignment – Answer Sheet

**Student name:** Derrick Frimpong Buabeng
**Date:** 16/12/2026

## Preparation: existing Digital Twins

### Example 1: 3D Heritage Atlas


| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | The goal is to create a 3D interactive environment of Ghana's Heritage building for tourists to be able to explore it before visiting.|
| What questions can it answer? | What are the heritage buildings, where are they, how do they look like and how to reach it from the capital city? |
| What is positive? | The project is positive because tourists can preview heritage buildings, have knowledge of the history behind them and be able to compare routes and travel times to the buildings. It will also help the Ghana Tourism Authority in terms of tourism promotion and could serve as a platform to attract visitors more effectively.Moreover, it could be a source of reference for future maintenance for proper preservation of the buildings.  |
| What would you have done differently? | The creation and integration of an LoD 3 model in a 3D environment that shows the heritage buidlings and information about them as well as the route to the buildings using network analysis. The most significant difference the project can make is the use of Ai for the creation of the 3D model in a Blender environment. It will use the combination of several photographs of the buildings and the use of some AI plugins in building the editable version of the model in Blender. |
| Who are the target audience and stakeholders? | The project has 2 user groups: primary and secondary users. Primary users will be domestic and international tourists visiting the heritage sites; they want to see what the place looked like in the 3D model, how long it will take to get there, and where they can get the best guidance. For secondary uses, I'm looking at institutions like the Ghana Museums and Monuments Board, Ghana Tourism Authority and various tourism organisations in Ghana that may want to market these heritage sites effectively to attract visitors.  |
| How are outcomes measured? | The outcomes of the project can be measured by whether the model is able to provide an interactive environment that tourists can preview heritage buildings before visiting; whether tourists are able to compare alternative routes from the capital city to the heritage building sites. This could be travel distance, estimated travel time and identification of the fastest and shortest distances. Again, it can be measured by whether it is able to provide some historical information about the heritage buildings and whether the users are able to make some practical decision before visiting the buildings.|


## 1. Decision Making

### 1.1 Your study case

**Study case:** 
Over the years, Ghana has experienced significant tourism growth. The Year of Return and various government initiatives to make tourism a lucrative sector in Ghana have been widely publicized, and many foreigners come to Ghana to enjoy its serene tourist sites. However, most of the heritage buildings tourists come to see are rapidly deteriorating, and maintenance is sometimes difficult because there are no reference models. Therefore, modelling heritage buildings would help provide a preview of what they look like and serve as a reference point for proper maintenance. It will also help tourists see where they are going, get 3D views, see pictures, and get a feel for it before deciding to travel. Considering who will use this module, I asked a key question: what can I learn about the heritage buildings before I visit, which route should I take from the capital city, and where will I arrive?

The project aims to build a 3D model and digital twin prototype that brings together the construction of various heritage buildings in Ghana, their historical significance, and an analysis of the network connecting them. The idea is to create a model that gives tourists firsthand information on how these heritage buildings look and what the journey is like to get there, mostly from the capital.
I have basically selected various tourist sites, but most importantly I am concentrating on various castles and forts that were built by the colonial masters during the trans  Saharan slave trade. So far, I have worked on Amsterdam Fort, Cape Coast Castle, and Elmina Castle; I have also included OSU Castle. The idea is to look at these castles and their relevance and history regarding the transatlantic slave trade, which enslaved people, especially in Ghana. The UN has also recognized these places, and the Ghana Museums and Monuments Board has various documents about them, so these two sources will guide my choice of castles for the project.
The idea would generally operate in two areas. First, I will create a 3D model, place it in a 3D environment with surrounding buildings and historical information and then conduct network analysis. The second part will use Accra as the origin and examine different routes from the capital to the various castles.


**What is your Digital Twin goal?**

The Digital Twin’s goal is to create an interactive 3D heritage platform that helps people explore Ghana’s historic castles and forts before visiting them.It combines realistic 3D building models, historical information, and route analysis from Accra so tourists can view sites such as Cape Coast Castle, understand their significance in the transatlantic slave trade, and compare travel distances and estimated times. It will also support the Ghana Museums and Monuments, Ghana Tourism Board and tourism organisations in documenting, visualizing, maintaining, and promoting these heritage sites.

**What questions can your Digital Twin answer?**

1. What will the heritage site look like before I visit?
2. What is the castle’s historical significance?
3. Which route should I take from Accra?
4. How far is the journey and how long may it take?
5. Which route is shortest or fastest?
6. Where will I arrive?

**Who are your target audience and stakeholders?**



| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Domestic and international tourists | People planning to visit Ghana’s heritage castles and forts. | A clear preview of the site, trustworthy historical context, and confidence about how to travel there from Accra. | An easy interactive 3D view; photographs and historical information; destination location; alternative routes; travel distance and estimated travel time. | Low | Low to Medium |
|Ghana Museums and Monuments Board (GMMB) | The heritage-management authority responsible for museum and monument resources.| A useful way to document, visualize, maintain, and present heritage sites accurately and respectfully. | A controllable 3D representation; credible historical content; appropriate visual detail; data provenance and attribution; a platform that supports heritage promotion without misrepresenting the sites. | Medium to high | High |
|Ghanaian Tourism Authority and Organisations | Institutions that market heritage destinations and seek to attract visitors.| More informed prospective visitors and stronger, effective promotion of Ghana’s heritage tourism.| Engaging 3D visualisations; concise visitor information; route and journey guidance; shareable maps and site content that can support destination marketing. | Medium | Medium to High|
**Summary of the user requirements: what are the expected outcomes and measurements?**


Tourists expect to virtually explore Ghana’s heritage sites, understand their historical significance and make informed travel decisions before visiting. The digital twin will enable users to visualize heritage buildings in 3D, access historical information and compare alternative routes from Accra based on travel distance and estimated journey time. Heritage authorities will also use the platform to document and promote these sites through interactive visualisation.

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.


| Indicator name | Description | Unit of measurement | Frequency |
|---|---|---|---|
| Heritage site coverage | Number of selected heritage sites available for interactive 3D exploration. | Number of sites | Quarterly |
| Travel distance | Shortest road distance from Accra to each heritage site. | Kilometres (km) | Per route request |
| Estimated travel time | Estimated driving duration from Accra to each heritage site. | Minutes | Per route request |
| Travel time savings | Difference in travel time between the shortest and fastest routes. | Minutes | Per route comparison |
| Historical information availability | Percentage of heritage sites with accessible historical information. | Percentage (%) | Quarterly |



## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
|---|---|---|---|---|---|
| Building footprints | Establish the geometry, location and spatial extent of heritage buildings and surrounding structures. | Yes | Open data (ODbL) | [OpenStreetMap](https://www.openstreetmap.org/) | Extract building polygons using QuickOSM in QGIS. |
| Road network | Calculate the shortest and fastest routes from Accra to the selected heritage sites. | Yes | Open data (ODbL) | [Geofabrik Ghana](https://download.geofabrik.de/africa/ghana.html) | Download and process the road network using Python and NetworkX. |
| Architectural photographs | Support AI-assisted 3D reconstruction of building exteriors and architectural details. | Partly | Mixed licences | [Google Images](https://images.google.com/), Instagram and Facebook | Collect photographs from different angles and verify reuse permissions. |
| Historical information | Provide tourists with information about the history and cultural significance of heritage sites. | Yes | Publicly accessible, copyrighted | [Ghana Museums and Monuments Board](https://gmmb.gov.gh/) | Retrieve, verify, summarise and reference historical records. |
| Building dimensions and heights | Improve the geometrical accuracy and proportions of the 3D models. | Partly | Mixed sources | Architectural photographs and available building records | Estimate dimensions from photographic references and verify where measurements are available. |
| Heritage site coordinates | Support the geographical positioning of 3D models and identification of routing destinations. | Yes | Open data (ODbL) | [OpenStreetMap](https://www.openstreetmap.org/) | Extract and verify geographical coordinates in QGIS. |
| 3D heritage models | Enable interactive virtual exploration of heritage buildings. | Partly | Project-generated, subject to source licences | Existing project files | Generate models using Contour3D with Firecrawl-supported research, refine in Blender and export as GLB. |
| Basemap and map tiles | Provide geographical context for heritage buildings and travel routes. | Yes | Commercial service | [MapTiler Cloud](https://www.maptiler.com/cloud/) | Access map tiles through an API key and integrate them using MapLibre GL JS. |
| Road speed and travel-time data | Estimate journey duration and compare alternative routes. | Partly | Open and derived data | [OpenStreetMap](https://www.openstreetmap.org/) | Extract available speed limits and estimate missing speeds using road classifications. |


## 3. Process and Analysis

### 3.1 How can the data interact with each other?

The different datasets will interact through their geographical locations and unique heritage site identifiers. Building footprints will provide the spatial foundation for the 3D models, while architectural photographs will guide the reconstruction of their physical characteristics. Historical information will be linked to each heritage building through a unique site identifier, allowing users to retrieve relevant information when selecting a building. The road network will connect Accra to the respective heritage sites, enabling the calculation and comparison of travel distances and estimated journey times. These datasets will be integrated into an interactive geographical environment, allowing users to simultaneously explore the heritage buildings, their historical significance and spatial accessibility.

### 3.2 How can you process the data?

Building footprints and road networks will be extracted from OpenStreetMap and processed in QGIS to correct geometrical inconsistencies, harmonise coordinate reference systems and select relevant spatial features. Architectural photographs and building footprints will support AI-assisted 3D reconstruction using Contour3D and Firecrawl, followed by inspection and refinement in Blender. The resulting models will be exported in GLB format for web visualisation. Network analysis will be conducted in Python using OSMnx and NetworkX to determine the shortest and fastest routes based on road segment lengths and estimated travel speeds. Historical information will be verified, organised and linked to the respective heritage sites. Finally, the processed datasets will be integrated using MapLibre GL JS, Three.js and MapTiler to develop the interactive digital twin.

### 3.3 Flowchart

![Methodological workflow for the development of the Ghana Heritage Digital Twin](figures/flowchart.png)

### 3.4 Methods and tools


| Step | Method | Tool | Why this choice? |
|---|---|---|---|
| Spatial data acquisition | Extraction of building footprints and road networks | QGIS and QuickOSM | Provides access to open geographical data and allows the selection of relevant spatial features. |
| Spatial data preprocessing | Geometry correction, clipping and coordinate transformation | QGIS | Ensures spatial consistency and compatibility between datasets. |
| Architectural reference collection | Web-based information retrieval and photograph collection | Firecrawl and manual collection | Supports the acquisition of architectural references from multiple sources. |
| 3D model generation | AI-assisted 3D reconstruction using photographs and building footprints | Contour3D | Facilitates the generation of editable 3D models from photographic and spatial references. |
| Model refinement | Geometry editing, material assignment and visual inspection | Blender | Allows manual correction and improvement of the AI-generated models. |
| Network analysis | Graph-based shortest and fastest path analysis using Dijkstra's algorithm | Python, OSMnx and NetworkX | Enables route comparison based on distance and estimated travel time. |
| Spatial data storage | Organisation of vector geometries and associated attributes | GeoPackage | Supports multiple spatial layers within a single portable database. |
| Spatial data visualisation and testing | Interactive exploration and verification of spatial layers | Leafmap and Jupyter Notebook | Allows preliminary testing of spatial relationships and analytical outputs. |
| Spatial data services | Publication of spatial features through OGC API - Features | pygeoapi | Supports standardised access to spatial datasets and interoperability. |
| Basemap integration | Web-based map tile rendering | MapTiler Cloud | Provides geographical context for the heritage sites and travel routes. |
| Interactive map development | Web-based geographical visualization | MapLibre GL JS | Supports interactive navigation, spatial layer management and route visualization. |
| 3D model visualisation | Rendering georeferenced GLB models | Three.js | Enables interactive exploration of detailed 3D models within the map environment. |
| System validation | Spatial verification, functional testing and user evaluation | QGIS, Blender and user feedback | Ensures that the integrated prototype satisfies the established user requirements. |
| Local deployment | Local web hosting | Python HTTP server | Allows the prototype to be tested and demonstrated without public hosting. |

## 4. Insights

### 4.1 UI mockup

![Proposed user interface of the Ghana Heritage Atlas](figures/ui-mockup.png)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

Users will interact with the digital twin through an interactive map interface where they can select a heritage site, explore its 3D representation by zooming, rotating and tilting the model, and access historical information and photographs. Users can also switch between 2D and 3D views, activate or deactivate surrounding buildings and compare the shortest and fastest routes from Accra to their selected destination based on travel distance and estimated journey time.

**What are the expected outcomes?**

The digital twin is expected to provide tourists with a better understanding of the architectural characteristics, historical significance and geographical accessibility of Ghana's heritage sites before undertaking a physical visit. It will support informed travel decisions by allowing users to compare alternative routes and estimated travel times. Additionally, the Ghana Museums and Monuments Board and other tourism institutions can use the platform to promote heritage tourism, support digital documentation and increase public awareness of Ghana's cultural heritage.


## ADDITIONAL INFORMATION

### Weekly Plan

| Week | Planned work and evidence | Fallback |
| :--- | :--- | :--- |
| **14–20 Dec** | Submit the plan by 16 December at 17:00. | Resolve data restrictions with the coordinator. |
| **21–27 Dec** | Gather images of the selected heritage buildings and organise them for modelling. | Model areas with insufficient photographic coverage manually. |
| **28 Dec–3 Jan** | Refine the GLB model, verify its geographical placement and test the desktop viewer. | Reduce mesh complexity and texture size. |
| **4–10 Jan** | Calculate routes, test speed assumptions and check both API collections. | Repair network gaps and retest a smaller area. |
| **11–17 Jan** | Integrate 3D views, historical information and routes. Conduct user testing and an offline test. | Prioritise the local map and core journeys. |
| **18–24 Jan** | Record the demonstration for the presentation by 22 January at 17:00. | Use the recorded demonstration if live rendering fails. |
| **25–29 Jan** | Check credits and reproducibility. Submit the final project by 29 January at 17:00. | Document incomplete functionalities and limitations. |
