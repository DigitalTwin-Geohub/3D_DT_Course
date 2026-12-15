# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** _your name_
**Date:** _submission date_

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ 1] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: _Visualising Exisiting Data_

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I collected and processed existing geographical datasets, including AHN elevation tiles and 3DBAG building data. TerraSculptor was used to generate and visualise the terrain, while Blender was used to integrate the campus buildings into the 3D environment.._
- **What did you struggle with, and how did you solve it?**
  _Although data acquisition and terrain visualisation were relatively straightforward, positioning the campus buildings in Blender was challenging. The buildings were either not visible or could not be repositioned, preventing me from progressing beyond Step 6. After several attempts and restarting my laptop, I successfully continued with the exercise._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _This exercise provided foundational knowledge of elevation data acquisition, terrain generation and the integration of existing 3D building data. I intend to apply a similar workflow to generate the terrain and represent the existing municipal precinct in Swakopmund, using alternative datasets available for Namibia.._

### Exercise A2: _QGIS to Blender_

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I followed the exercise workflow to transfer geographical data from QGIS into Blender and develop a 3D representation by manipulating and connecting geometrical features.._
- **What did you struggle with, and how did you solve it?**
  _The main challenge was connecting vertices, particularly when attempting to join the water feature to the building geometry as required by the exercise. I addressed this challenge by revisiting the instructions, exploring Blender's editing functionalities and experimenting with different modelling techniques until the desired geometry was achieved._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _This exercise improved my understanding of the integration between GIS and 3D modelling environments, particularly geometry manipulation and spatial alignment. These skills will be applied when transferring building footprints, road networks and other spatial features from QGIS into Blender for the proposed municipal development.._

### Exercise A3: _3D Building in Blender_

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I developed a 3D building model in Blender using extrusion and geometry-editing techniques. Architectural elements, including windows, colours and materials, were incorporated to improve the visual representation of the building.._
- **What did you struggle with, and how did you solve it?**
  _The placement and alignment of windows, assignment of colours and integration of the background map were particularly challenging. Through repeated experimentation and revisiting the exercise instructions, I improved my understanding of Blender's modelling and material assignment functionalities. The exercise also highlighted the importance of precision, attention to detail and creativity.._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _This exercise is directly relevant to my final project, as I intend to design and model a proposed two-storey municipal office building. The acquired skills will support the representation of building dimensions, architectural features, facades, materials and other infrastructure, including garages and shaded parking facilities.._

### Exercise A4: _OpenStreetMap to 3D Model_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I defined and projected the area of interest, extracted relevant OpenStreetMap data and processed different road network categories in QGIS. Buffering operations were performed to represent road widths, and the resulting datasets were saved as separate shapefiles for subsequent 3D modelling._
- **What did you struggle with, and how did you solve it?**
  _The main challenge was buffering all the required road network categories. Of the 14 categories, I successfully buffered nine, while difficulties with the remaining five prevented their completion. Although the exercise was not fully completed, it improved my understanding of spatial data filtering, buffering and the preparation of individual geographical layers.._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _This exercise is particularly relevant because OpenStreetMap will serve as one of the primary geographical data sources for my digital twin. The acquired skills will enable me to extract, filter and process building footprints and road networks within the selected area of interest in Swakopmund. Buffering techniques will also support the representation of road widths and accessibility arrangements surrounding the proposed municipal office building.._

### Exercise A5: _3D Visualisation in Twinmotion_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I integrated building models and road networks into Twinmotion to develop a realistic 3D environment. I adopted an alternative workflow by extracting building data from OpenStreetMap through QGIS, aligning the buildings and road networks in Blender, and exporting the models in FBX format for visualisation in Twinmotion. Materials and vegetation were subsequently added to enhance the visual quality of the environment.._
- **What did you struggle with, and how did you solve it?**
  _Several challenges were encountered, including buildings appearing above the terrain, difficulties positioning individual datasets independently and incorrect building orientation. Initially, Twinmotion moved the buildings and road networks simultaneously, making spatial alignment difficult. Through repeated experimentation with object selection, positioning and transformation functionalities, I managed to manipulate the datasets independently. The building previously modelled in Blender was also imported upside down, requiring further adjustments to correct its orientation. These challenges were addressed through iterative problem-solving and exploration of the software. I did not follow the workflow instructions, I had to brench out to other sources to help me understand why my output was not working or looking like that of the workflow instructions_
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Twinmotion will serve as the primary visualisation environment for my final digital twin. The skills acquired will support the integration of existing and proposed buildings, road networks, parking facilities, vegetation and pedestrian infrastructure. Furthermore, Twinmotion will enable the production of realistic rendered images, aerial perspectives, street-level visualisations and an animated fly-through of the proposed municipal development.._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._
