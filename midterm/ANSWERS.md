# Midterm Assignment – Answer Sheet

**Student name:** Jiaxi Shi
**Date:** 16/12/2026

## Preparation: existing Digital Twins

### Example 1: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | --- |
| What questions can it answer? |--- |
| What is positive? | --- |
| What would you have done differently? | --- |
| Who are the target audience and stakeholders? | --- |
| How are outcomes measured? | _Your answer here._ |

### Example 2: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** _Your answer here._

**What is your Digital Twin goal?**

- To support the heat resilience in Nijkerk through redesign of outdoor green space.

**What questions can your Digital Twin answer?**

- How do the spatial changes in greenerey affect the outdoor heat environment of Nijkerk.

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Municipal planners | Professionals responsible for spatial planning. | Feasible urban renewal plans. | Clear results and scenario comparison. | High – Familiar with GIS. | Medium – Knowledge of urban planning. |
| Landscape architects | Designers of public outdoor spaces. | Attractive and thermally comfortable outdoor spaces. | Interactive editing of trees and surface materials. | Medium – Familiar with 3D modelling. | High – Expertise in outdoor space design. |
| Urban greenery specialists | Professionals responsible for urban vegetation. | Healthy trees and suitable planting locations. | Tree data and underground utility information. | Medium – Familiar with vegetation maps. | High – Expertise in vegetation and planting conditions. |
| Climate adaptation advisors | Municipal advisors on climate adaptation. | Reduced heat stress. | Heat stress maps and reliable simulation results. | Medium – Familiar with GIS. | High – Expertise in climate adaptation. |

**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

The expected outcome is an interactive DT customized for Nijkerk. It allows users to assess the potential thermal impacts of spatial interventions by interactively modifying spatial objects. 

The editable objects include trees (location, crown radius and species), ground surface types (asphalt, clay brick paving, concrete paving, permeable paving, gravel, grass, and bare soil) and roof surface types (red roof tiles, dark roof tiles, bitumen roofing, cool roof, green roof). 

The measurable thermal impacts include Land Surface Temperature (LST) and Physiological Equivalent Temperature (PET).These two indicators will be compared before and after spatial interventions.

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Land Surface Temperature (ΔLST) | Difference in mean LST across outdoor ground surfaces between the baseline and intervention scenarios, simulated on 21 June at 15:00 under identical meteorological conditions. | °C | For each intervention scenario |
| Physiological Equivalent Temperature (ΔPET) | Difference in mean PET at pedestrian level across public outdoor spaces between the baseline and intervention scenarios, simulated on 21 June at 15:00 under identical meteorological conditions. | °C | For each intervention scenario |

Add as many indicators as you need.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| 3D building geometry | Represent buildings and roofs, calculate shading and simulate airflow. | Yes | Open data | [3DBAG](https://3dbag.nl/) | Download 3D building models for the study area and its surroundings. |
| Ground surface geometry and types | Identify roads, sidewalks, paved areas, grass, bare soil and water bodies. | Partly | Both | [BGT – PDOK](https://app.pdok.nl/kadaster/bgt/download-viewer/) | Download BGT polygons and refine surface classifications using satellite images or municipal data. |
| Roof surface types | Assign thermal properties to existing roofs and allow users to modify roof surfaces. | Partly | Both | [PDOK aerial imagery](https://app.pdok.nl/viewer/) | Identify roof surface types through satellite images, municipal records, or field observations. |
| Tree locations，species, and crown radius | Represent existing trees and allow users to add, move or remove trees. | Partly | Both | [BGT](https://app.pdok.nl/kadaster/bgt/download-viewer/), [Municipality of Nijkerk](https://www.nijkerk.eu/) | Combine BGT vegetation objects (species, and crown radius) with municipal tree inventories (location). |
| Thermal properties of surface materials | Define albedo, emissivity, thermal conductivity and heat capacity. | Yes | Literature / licensed model databases | [ENVI-met database](https://envi-met.info/doku.php?id=filereference:dbssystem) | Collect representative values from material databases and scientific literature. |
| Biophysical properties of vegetation | Represent leaf area density, solar radiation interception and evapotranspiration. | Yes | Literature / licensed model databases | [ENVI-met database](https://envi-met.info/doku.php?id=filereference:dbssystem) | Assign representative vegetation parameters based on tree species. |
| Meteorological data | Define boundary conditions for thermal simulations, including air temperature, humidity, wind speed and solar radiation. | Yes | Open data | [KNMI Data Platform](https://dataplatform.knmi.nl/) | Download hourly meteorological observations from Nijkerk weather station. |

Add as many datasets as you need.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

Geometric and semantic data are linked through spatial objects. Each tree, ground surface and roof surface is associated with its geometric and physical properties.

Building and tree geometries affect shading, solar radiation and airflow. Tree species and crown size affect shading and evapotranspiration. Ground and roof surface types determine their thermal properties. Meteorological data provide boundary conditions for thermal simulations. Underground utility data provide spatial constraints for tree planting.

These datasets serve as inputs to ENVI-met. When users modify spatial objects, the corresponding input parameters are updated to recalculate LST and PET.

### 3.2 How can you process the data?

1. Collect spatial and meteorological data for the study area and its surroundings.
2. Transform spatial datasets into a common coordinate reference system (EPSG:28992), clean and clip the data.
3. Integrate building geometry, tree geometry, terrain and surface classifications into a 3D spatial model.
4. Assign thermal properties to surface materials and biophysical properties to vegetation using the ENVI-met database.
5. Convert spatial data into the grid-based model required by ENVI-met.
6. Generate a baseline scenario and alternative scenarios through interactive spatial editing.
7. Run ENVI-met simulations for each scenario under identical meteorological conditions.
8. Extract LST from the simulation outputs and calculate PET using ENVI-met BIO-met.
9. Visualize LST and PET as spatial distribution maps and compare the results with the baseline scenario.

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Data collection | Retrieve open spatial data. | PDOK, 3DBAG | Provide spatial data for Nijkerk. |
| Data preprocessing | Clean, transform and integrate spatial data. | QGIS, Python | Prepare consistent spatial datasets. |
| 3D visualization | Render buildings, trees and ground surfaces. | Three.js | Supports interactive web-based 3D visualization. |
| Scenario design | Modify spatial objects and their attributes. | Three.js, JavaScript | Allows users to create alternative scenarios. |
| Thermal simulation | Physics-based microclimate simulation and assessment of LST and PET. | ENVI-met | Assess the thermal impacts of spatial interventions. |
| Scenario comparison and visualization | Calculate and visualize changes in LST and PET. | Python, Three.js | Provide visual and quantitative feedback to users. |

## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

<!-- Uncomment and update this line to show your image:
![UI mockup of the Digital Twin](figures/ui-mockup.png)
-->

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

Users can navigate the 3D model, select spatial objects and modify their attributes. They can add, remove or relocate trees, adjust tree species and crown radius, and change ground and roof surface types. After editing, users can run thermal simulations and compare the results with the baseline scenario. They can further adjust their designs based on the assessment results.

**What are the expected outcomes?**

Users can see how their design changes affect surface temperature and outdoor thermal comfort. LST and PET maps show where thermal conditions improve or worsen. Users can also compare the indicator values of different scenarios to find a suitable design.
