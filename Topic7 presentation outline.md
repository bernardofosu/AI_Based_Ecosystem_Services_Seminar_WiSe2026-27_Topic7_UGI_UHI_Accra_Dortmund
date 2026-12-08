# 🌳🔥 Topic 7: AI-Driven Assessment of Urban Green Infrastructure and the Urban Heat Island Effect

## 📋 Topic description

> Examines how machine learning on drone and satellite imagery maps urban green infrastructure and supports heat mitigation. Explains the causes and health effects of urban heat islands and critically assesses whether targeted placement of green interventions outperforms uniform distribution.

**Legend:** 📚 literature · 💻 notebook (Accra case study) · 🤖 AI / machine learning · 🆕 new slide

---

## 🗂️ Slide outline

| # | Section | Slide | Content | Source |
|---|---|---|---|---|
| 1 | | 🎬 Title | | |
| 2 | **1. Background** | 🌳 What is urban green infrastructure? | Parks, street trees, green roofs, gardens, as a network | 📚 needs source |
| 3 | | 🔥 Urban heat island: causes | Sealed surfaces, low vegetation, building geometry, waste heat | 📚 Oke (1982) + others |
| 4 | | 🌡️ Surface UHI vs air temperature UHI | LST from satellite is not the air people feel | 📚 needs source |
| 5 | | 🏥 Health effects of heat | Heat stress, vulnerable groups | 📚 Gyimah et al. (2023), Wemegah et al. (2020), Borsah et al. (2025) (check) |
| 6 | | 🍃 How green cools | Shade and evapotranspiration; trees vs dry grass | 📚 Norton et al. + needs source |
| 7 | | 📏 Limits of traditional planning | Fixed green norms (m² per person), no heat data, uniform standards | 📚 needs source |
| 8 🆕 | **2. AI for UGI** | 🤖 AI, ML, DL and GeoAI | Three circles: AI contains ML, ML contains DL; rules vs learning from examples; supervised vs unsupervised; GeoAI = AI + geographic data | 📚 VoPham et al. (2018) + needs source |
| 9 🆕 | | 🧭 How AI assesses UGI: four tasks | 1. Detection (where is the green?) 2. Function (how much does it cool?) 3. Prediction (what if?) 4. Placement (where should it go?). Roadmap for the rest of the talk | 📚 needs source (review paper) |
| 10 | **3. Detection** | 🛰️ Data: satellite vs drone | Satellite: whole city, 10 to 30 m, free, repeated. Drone: cm, single trees and roofs, small areas, costly | 📚 needs source |
| 11 🆕 | | 🚁 Deep learning on drone imagery | CNN / U-Net for tree crowns and green roofs (links to Topic 2); satellite for the whole city, drone for detail in priority areas | 📚 needs source |
| 12 | | 🤖 Mapping green with ML | Random Forest land cover map, 86% accuracy | 💻 Steps 5 to 12 + 📚 Breiman (2001) |
| 13 | | 🗺️ Heat map from the Landsat thermal band | LST, LST per land cover class, SUHI +1.4 °C, transect | 💻 Steps 13 to 15 |
| 14 | | 🌾 Land cover green vs NDVI | r = −0.10 vs −0.60: why dry savanna grass hides the cooling | 💻 Step 17 |
| 15 | **4. Prediction** | 🤖 Random Forest regression: learning heat | Inputs NDVI, built-up, bare, water; output LST; spatial test (R², RMSE) | 💻 Step 18 |
| 16 | | 🤖 Which predictors drive heat? | RF feature importance (or SHAP): how much NDVI vs built-up matters | 💻 Step 18 + 📚 needs source (SHAP) |
| 17 | | 🤖 Scenario prediction: "what if we add green?" | Add +251 km², raise NDVI per cell, the model predicts the new LST, cooling = before minus after | 💻 Step 20 |
| 18 | **5. Assessment** | 🎯 Heat vulnerability and priority (PI_GI) | Heat (main weight) + low NDVI + people; the 🔴🟠🟡🟢 matrix | 💻 Step 19 + 📚 Perdinan et al. (2026) |
| 19 | | ⭐ Core question: targeted vs uniform | Same budget, different place; criteria: cooling per km², people reached, hotspot relief, fairness | 📚 studies on both sides |
| 20 | | ⚖️ Evidence for both sides | Targeted: more cooling per tree. Uniform: fairness. Trade-offs: green gentrification, space, water | 📚 Zhou (2021), McDonald (2024), Fung (2024), Li (2023), Taylor (2024), Bosch (2021) |
| 21 | | 📊 Accra result: targeted vs uniform | Predicted cooling, people reached, cooling in the hottest cells | 💻 Step 21 |
| 22 | **6. Conclusion** | ⚠️ Limitations | **Data:** LST is not air temperature, dry-season mid-morning images, 4 classes, mixed pixels, 1 km cells, one year, no drone data. **AI:** 86% accuracy, the RF cannot extrapolate, "space for time", black box | 💻 our findings + 📚 |
| 23 | | ✅ Conclusion | AI shows where green helps most, but planners decide (fairness, cost, land) | |
| 24 | | 📚 References | | |

---

## 🔥 Priority matrix (slide 18)

| | 🌿 Low NDVI | 🌳 High NDVI |
|---|---|---|
| 🔥 **Hot** | 🔴 Highest priority: add new trees | 🟠 High priority: wrong type of green, upgrade grass to trees |
| ❄️ **Cool** | 🟡 Low priority | 🟢 Lowest priority |

**Score:** priority = 0.5 × heat + 0.2 × lack of green (1 − NDVI) + 0.3 × people (each scaled 0 to 1). The weights are our own choice: state the reason, run a sensitivity test, and compare with Perdinan et al. (2026).

---

## 📏 Criteria for "outperforms" (slide 19)

| Criterion | Question |
|---|---|
| 🌡️ Cooling efficiency | °C cooling per km² of new green |
| 👥 People reached | People living in cells that cool by at least 0.5 °C |
| 🔥 Hotspot relief | Cooling in the hottest 10% of cells |
| ⚖️ Fairness | Does every area get something, or only a few? |

---

## 🤖 Where AI is used

| Part | AI? | Method |
|---|---|---|
| 🗺️ Mapping green | ✅ | Random Forest classification (supervised ML) |
| 🌡️ Heat map | ❌ | Physical formula (thermal band to °C) + statistics |
| 🔮 Scenario prediction | ✅ | Random Forest regression |
| 🎯 Placement | ❌ | PI_GI weighted score (optional: model-based optimization) |
| 🌀 Heat hotspot types (optional) | ✅ | K-means clustering (unsupervised ML) |

---

## ✏️ Notes and open points

- ⚠️ Wemegah et al. (2020): check whether the UHI value is 5.79 °C or about 4.9 °C (maximum or mean).
- ⚠️ Explain why our SUHI (+1.4 °C) is smaller than published values: different method, hot dry savanna as the rural reference, dry-season mid-morning images.
- ⚠️ Borsah et al. (2025): verify the claim on socioeconomic differences in heat vulnerability.
- 🔎 Search terms for the drone slides: "UAV urban green space mapping deep learning", "drone tree crown segmentation U-Net urban", "UAV thermal imagery urban heat island", "UAV vs Sentinel-2 urban vegetation comparison".
- 🔎 Search terms for the AI slides: "machine learning urban green infrastructure review", "GeoAI urban heat island review", "explainable machine learning land surface temperature SHAP".
- ⏳ Slides 15 to 17 and 21 depend on notebook Steps 18 to 21 (not built yet).
- ⏱️ 24 slides: if too long, merge slides 4 and 7, or 10 and 11.