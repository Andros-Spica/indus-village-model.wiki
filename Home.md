## What is the Indus Village model?

This repository holds a collection of files associated with the Indus Village model, including separate modules implementations, demonstrations, tests, and pseudo-code diagrams.

The overall design of the Indus Village model is as follows:

[[https://github.com/Andros-Spica/indus-village-model/blob/master/diagrams/00-OverallDesign.png | width=400px | alt=Overall design]]

[Link to file](https://https://github.com/Andros-Spica/indus-village-model/blob/master/diagrams/00-OverallDesign.png)

## Submodels and integrated versions

1. Weather model (design: :white_check_mark:, 
    1. Base version
    2. Weather model with spatial diversity

2. Soil Water Balance model
(already integrated with Weather model)
    - [x] design
    - [x] implementation
    - [x] documentation
    1. Base version
    2. Soil Water Balance model with spatial diversity

3. Land model
    - [x] design
    - [ ] implementation
    - [ ] documentation
    1. Base version (only elevation)
    2. Land model with flow directions
    3. Land model with flow accumulations
    4. Land model with soil properties
    5. Land model with initial ecological communities

---
I1. Integrated Land Unit model version 1: Weather, Soil Water Balance, and Land models
---

4. Crop model
    - [x] design
    - [x] implementation
    - [x] documentation
    1. Base version
    2. Crop model with spatial diversity

---
I2. Integrated Land Unit model version 2: Weather, Soil Water Balance, Land, and Crop models
---

5. Household Demography model
    - [x] design
    - [x] implementation
    - [ ] documentation
    1. Base version

6. Food Storage model
    - [x] design
    - [x] implementation
    - [x] documentation
    1. Base version
    2. Food Storage model with local exchange mechanism

7. Nutrition model
    1. Base version

---
I3. Integrated Household economy model version 3: Weather, Soil Water Balance, Land, and Crop models
---

8. Household position model
    - [x] design
    - [x] implementation
    - [x] documentation
    1. Base version

9. Exchange model
    - [x] design
    - [x] implementation
    - [x] documentation
    1. Base version
