# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Derrick Frimpong Buabeng
**Date:** 16/12/2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [x] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing Existing Data

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

  In the first exercise, I downloaded elevation data from AHN and worked with the GeoTIFF files to prepare the terrain for visualisation. I also obtained existing 3D building data from 3DBAG and imported the data into Blender. This exercise introduced me to the process of accessing existing geographical datasets and visualizing them within a three-dimensional environment.

- **What did you struggle with, and how did you solve it?**

  Generally, I did not encounter any significant challenges during this exercise. Downloading the data from AHN and 3DBAG was relatively straightforward, and the exercise guidelines made it easy to follow the various steps. I was also able to import and visualize the datasets in Terresculptor without experiencing any major difficulties.

- **How useful is it for your own digital twin? Will you use it in your final?**

  Although my digital twin focuses on heritage buildings in Ghana, the knowledge acquired from this exercise will be useful in accessing and visualising existing geographical datasets. Since AHN and 3DBAG are specific to the Netherlands, I will have to explore alternative data sources for Ghana. However, the procedure for preparing and integrating existing geographical data into a 3D environment will be relevant to my final project.

### Exercise A2: QGIS to Blender

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

  In this exercise, I worked with geographical data in QGIS and transferred the prepared shapefile into Blender for three-dimensional visualisation. I also learnt how to navigate the Blender viewport and inspect the imported geographical features from different perspectives.

- **What did you struggle with, and how did you solve it?**

  Since I was already familiar with QGIS, preparing the geographical data was relatively easy. However, importing a shapefile into Blender was a new experience for me. Following the exercise guidelines made the process quite straightforward. One challenge I occasionally encountered was that the imported shapefile disappeared from my view when navigating the Blender viewport. I was able to bring it back into view by adjusting my navigation and viewing position. With continuous practice, I became more comfortable navigating the scene.

- **How useful is it for your own digital twin? Will you use it in your final?**

  This exercise will be particularly useful for my final project because I will need to obtain building footprints of the selected castles and forts in Ghana using QGIS and QuickOSM. The footprints will provide the geographical foundation for generating the 3D models. Understanding how to transfer geographical data between QGIS and Blender will also help me inspect the relationship between the generated models and their actual building footprints.

### Exercise A3: 3D Building in Blender

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

  In this exercise, I created a three-dimensional building in Blender using various modelling techniques, including extrusion, face selection and material assignment. I learnt how to manipulate different parts of a building and assign materials to individual surfaces to distinguish between its architectural components.

- **What did you struggle with, and how did you solve it?**

  The most challenging part of this exercise was assigning materials to selected faces. On several occasions, I selected the faces and assigned the materials, but the changes did not appear as expected. I had to repeat the process, check my selections and follow the guidelines carefully before successfully assigning the materials. Working with extrusion for the first time was also challenging because I was still becoming familiar with the modelling tools in Blender. However, I eventually completed the building by following the instructions step by step.

- **How useful is it for your own digital twin? Will you use it in your final?**

  This is one of the most relevant exercises for my final project. Although I am using AI-assisted tools, particularly Contour3D, to generate the initial models of the heritage buildings, I will still need to inspect and manually modify the generated geometry in Blender. The knowledge acquired from this exercise will help me identify individual building components, select and modify faces, remove unnecessary geometry and correct architectural features that may have been inaccurately generated.

### Exercise A4: OSM to 3D Model

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

  In this exercise, I downloaded geographical features from OpenStreetMap and processed them in QGIS. I filtered the downloaded network data to extract the features required for the exercise and excluded unnecessary features such as waterways. I subsequently imported the processed data into Blender to create a three-dimensional representation of the selected geographical environment.

- **What did you struggle with, and how did you solve it?**

  One of the challenges I encountered was downloading and filtering the network data to obtain the features required for the exercise. Initially, I was unsure how to construct the appropriate expression in QGIS to select the relevant networks and exclude waterways. However, after working through the filtering process, I was able to extract the required features successfully. Importing the processed datasets into Blender was relatively easy because the previous exercises had already introduced me to the Blender environment and the procedures for importing geographical data.

- **How useful is it for your own digital twin? Will you use it in your final?**

  This exercise is directly relevant to my final project because OpenStreetMap will be one of my main sources of geographical data. I will use it to obtain building footprints, surrounding buildings and road networks connecting Accra to the selected heritage sites. The filtering techniques acquired from this exercise will help me identify relevant road features for network analysis and prepare the geographical context surrounding the heritage buildings.

### Exercise A5: Twinmotion

**Result**

[Watch Exercise A5 Video](figures/track-a/a5_result.mp4)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**

  In this exercise, I imported road networks, terrain and building models into Twinmotion to create a realistic three-dimensional environment. I also imported the building I had previously created in Blender and experimented with different materials, vegetation, landscape painting and terrain sculpting. Finally, I created images and videos of the model using different camera positions, lighting conditions and times of the day.

- **What did you struggle with, and how did you solve it?**

  This was the most challenging of the five exercises. Twinmotion required considerable computer memory, and becoming familiar with its interface was initially difficult. Although the interface appeared relatively simple, identifying the appropriate tools and understanding when to use them took some time.

  Initially, the buildings I imported were not visible. When they eventually appeared, they did not align with the road networks and terrain I had previously imported. I resolved this by downloading the buildings again, importing them into Blender and subsequently exporting them back into Twinmotion. This allowed the buildings to align with the other geographical features.

  Another challenge was that some parts of the facade of my Blender building were missing when imported into Twinmotion. I returned to Blender, corrected the orientation of the affected faces and exported the building again. This resolved the problem. However, assigning materials, adding trees, painting and sculpting the landscape were relatively straightforward. What interested me most was the ability to capture images and create videos of the completed environment.

- **How useful is it for your own digital twin? Will you use it in your final?**

  Although my final digital twin will primarily be developed using MapLibre and Three.js, Twinmotion has introduced me to the importance of visual presentation in communicating geographical and architectural information. I could use Twinmotion to produce supplementary images and promotional videos of the heritage buildings for tourism purposes. The experience of correcting missing faces and aligning imported models will also be useful when integrating my AI-generated heritage models into the interactive geographical environment.

---

