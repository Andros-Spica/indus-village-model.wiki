## What is the Indus Village model?

This repository holds a collection of files associated with the Indus Village model, including separate modules implementations, demonstrations, tests, and pseudo-code diagrams.

The overall design of the Indus Village model is as follows:

[[https://github.com/Andros-Spica/indus-village-model/blob/master/diagrams/00-OverallDesign.png | width=400px | alt=Overall design]]

[Link to file](https://https://github.com/Andros-Spica/indus-village-model/blob/master/diagrams/00-OverallDesign.png)

## Submodels and integrated versions

> **Task management legend**:  
> ⬜️ = to do  
> ✅ = completed (🔛 if still open for development)  
> ✏️ = under development  

1. [**Weather model**](https://github.com/Andros-Spica/indus-village-model/wiki/Weather-model)
    1. _**Base version**_  
        (design: ✅ , implementation: ✅ , documentation: ✅🔛)  
    2. _**Weather model with spatial diversity**_  
        (design: ✅ , implementation: ✅ , documentation: ✅🔛)  

2. [**Soil Water Balance model**](https://github.com/Andros-Spica/indus-village-model/wiki/Soil-Water-Balance-model)   
(already integrated with Weather model)  
    1. _**Base version**_  
        (design: ✅ | implementation: ✅ | documentation: ✅🔛)  
    2. _**Soil Water Balance model with spatial diversity**_  
        (design: ✅ | implementation: ✅ | documentation: ✅🔛)  

3. [**Land model**](https://github.com/Andros-Spica/indus-village-model/wiki/3.-Land-model)  
    1. _**Base version**_ (only elevation)  
        (design: ✅ | implementation: ✅ | documentation: ✏️)  
    2. _**Land model with flow directions**_  
        (design: ✅ | implementation: ✅ | documentation: ✏️)  
    3. _**Land model with flow accumulations**_  
        (design: ✅ | implementation: ✅ | documentation: ✏️)  
    4. _**Land model with soil properties**_  
        (design: ✅ | implementation: ✅🔛 | documentation: ✏️)  
    5. _**Land model with initial ecological communities**_  
        (design: ✏️ | implementation: ✏️  | documentation: ✏️)   

---

I1. **Integrated Land Unit model**: Weather, Soil Water Balance, and Land models  
        (design: ✅🔛 | implementation: ✏️ | documentation: ✏️)  

---

4. [**Crop model**](https://github.com/Andros-Spica/indus-village-model/wiki/4.-Crop-model)   
(already integrated with Weather and Soil Water Balance models)  
    1. _**Base version**_  
        (design: ✅🔛 | implementation: ✅🔛 | documentation: ✅🔛)  
    2. _**Crop model with spatial diversity**_  
        (design: ✅🔛 | implementation: ✅🔛 | documentation: ✅🔛)  

---

I2. **Integrated Land-Crop model**: Weather, Soil Water Balance, Land, and Crop models  
        (design: ✅🔛 | implementation: ✏️ | documentation: ✏️)

---

5. [**Household Demography model**](https://github.com/Andros-Spica/indus-village-model/wiki/5.-Household-Demography-model)
    1. _**Base version**_  
        (design: ✅🔛 | implementation: ✅🔛 | documentation: ✅🔛)  

6. [**Food Storage model**](https://github.com/Andros-Spica/indus-village-model/wiki/6.-Food-Storage-model)
    1. _**Base version**_  
        (design: ✅ | implementation: ✅ | documentation: ✅🔛)  
    2. _**Food Storage model with local exchange mechanism**_  
        (design: ✅🔛 | implementation: ✅🔛 | documentation: ✅🔛)  

7. [**Nutrition model**]()
    1. _**Base version**_  
        (design: ✅🔛 | implementation: ⬜️ | documentation: ⬜️)  

---

I3. **Integrated Household economy model**: household demography, food storage, and nutrition models  
        (design: ✅🔛 | implementation: ⬜️ | documentation: ⬜️)  

---

---

I4. **Integrated Land-Household economy model**: integrated land unit and household economy models  
        (design: ✅🔛 | implementation: ⬜️ | documentation: ⬜️)  

---

8. [**Household position model**]()  
    1. _**Base version**_  
        (design: ✅🔛 | implementation: ⬜️ | documentation: ⬜️)  

9. [**Exchange model**]()  
    1. _**Base version**_  
        (design: ✅🔛 | implementation: ⬜️ | documentation: ⬜️)  
