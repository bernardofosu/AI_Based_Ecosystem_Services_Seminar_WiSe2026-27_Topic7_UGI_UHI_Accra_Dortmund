# 🌳🔥 AI for Ecosystem Services: Urban Green Infrastructure and the Urban Heat Island

Seminar project for **M23 AI-Based Ecosystem Services**, TU Dortmund University, Faculty of Spatial Planning (WiSe 2026/27).
Topic 7: *AI-Driven Assessment of Urban Green Infrastructure and the Urban Heat Island Effect.*

📋 **Topic description (from the lecturer):**

> Examines how machine learning on drone and satellite imagery maps urban green infrastructure and supports heat mitigation. Explains the causes and health effects of urban heat islands and critically assesses whether targeted placement of green interventions outperforms uniform distribution.

👤 Author: Bernard Ofosu

<img src="ML_image.png" width="600">

*Image: Syracuse University, School of Information Studies.*

---

## 🎯 What this project does

The project links machine learning to one ecosystem service: **cooling by urban green**. It uses Greater Accra, Ghana, as the case study. Dortmund and its district Innenstadt-Ost are used as a comparison for land surface temperature (LST) and the surface urban heat island (SUHI).

The notebook answers one research question:

> ❓ **Does targeted placement of green interventions outperform uniform distribution?**

Machine learning is used in two workflows.

| Workflow | Aim | Method |
|---|---|---|
| 🗺️ 1. Mapping urban green | Map land cover (supply of the service) | Random Forest classifier on Sentinel-2 |
| 🌡️ 2. Predicting heat | Measure how much green cools, predict cooling of new green, compare placements | Random Forest regressor on Landsat LST |

The four AI tasks along the ecosystem service chain:

| AI task | Service component | Method |
|---|---|---|
| 🗺️ Map | Supply (green) and demand (heat) | Random Forest classifier, Landsat LST |
| 📏 Measure | How much the green cools | Random Forest regressor |
| 🔮 Predict | Cooling after new green | Scenario prediction |
| 📍 Place | Benefit to people | Priority index, targeted vs uniform |

---

## 📊 Main results (Greater Accra)

🛰️ **Land cover classification (Random Forest, 16 predictors)**

| Class | Correct / test points |
|---|---|
| 💧 Water | 28 / 31 |
| 🌿 Vegetation | 136 / 147 |
| 🏜️ Bare land | 12 / 19 |
| 🏙️ Built-up | 62 / 79 |
| ✅ **Overall accuracy** | **86.2%, Kappa 0.77** |

🤖 **LST regression (Random Forest regressor, 1 km grid)**

- Inputs: NDVI, built-up share, bare land share, water share
- Spatial 5 km block cross-validation: **R² 0.61, RMSE 1.46 °C**
- Variable importance: NDVI 77%, built-up 17%, water 6%, bare land 0%

⚖️ **Targeted versus uniform greening (same area of new green, 251.4 km²)**

| | Uniform | Targeted (people first) |
|---|---|---|
| 👥 Residents cooled by at least 0.5 °C | 193,665 | 1,125,923 |

🔥 **Surface urban heat island, 2025 (Landsat 8 and 9 Level-2)**

| Area | Mean LST | SUHI |
|---|---|---|
| 🌧️ Accra, wet season | 37.1 °C | +2.5 °C |
| ☀️ Accra, dry season | 39.1 °C | −1.1 °C |
| 🇩🇪 Dortmund, whole year | 25.7 °C | +9.1 °C |
| 🏘️ Innenstadt-Ost, whole year | 27.3 °C | +5.0 °C |

SUHI = mean LST of the inner city (at least 50% built-up within 500 m) minus mean LST of the rural reference (vegetated, less than 10% built-up).

> 📝 **Note:** The accuracy values are seminar practice. For the MSc thesis, more training points will be collected, the classification will be repeated in several rounds, and Random Forest will be compared with Support Vector Machine.

---

## 📁 Repository structure

| File or folder | Content |
|---|---|
| 📓 `AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund.ipynb` | Main notebook, run locally in VS Code. To run it in Google Colab, upload the notebook and your training points to Google Drive and set the path (see Option 3) |
| 🇬🇭 `Accra/` | Greater Accra study area shapefile |
| 🇩🇪 `dortmund/` | Dortmund city boundary shapefile |
| 🏘️ `Innenstadt-Ost shapefile/` | Innenstadt-Ost district boundary |
| 📍 `training_points/` (`bareland.csv`, `builtup.csv`, `vegetation.csv`, `water.csv`) | Training points per land cover class |
| 💾 `cache/` | Saved intermediate results, so long Earth Engine steps do not need to run again. Created automatically on the first run |
| ⚙️ `environment.yml` | Conda environment for running locally |
| 🔑 `GEE_Registration_Guide.md` | How to register a Google Earth Engine project |
| 🛠️ `Troubleshooting_Notes_GEE_VSCode.md` | Fixes for common Earth Engine and VS Code errors |
| 🎤 `Topic7 presentation outline.md`, `Machine_Learning_for_Ecosystem_Mapping_Presentation.pptx` | Presentation material |
| 📋 `Course Outline/` | Seminar topic sign-up list (PDF and Excel) |
| 🔗 `Topic7_GitHub_Link_Bernard_Ofosu.pdf` | Links to this repository, the notebook and the presentation outline |
| 🖼️ `ML_image.png` | Image at the top of this README |

---

## 🛰️ Data

| Data | Source | Use |
|---|---|---|
| Sentinel-2 surface reflectance (10 m) | Copernicus, via Google Earth Engine | Land cover classification, NDVI |
| Landsat 8 and 9 Collection 2 Level-2 (30 m) | USGS, via Google Earth Engine | Land surface temperature |
| ESA WorldCover v200 (2021) | European Space Agency | Inner city and rural zones for the SUHI |
| Training points | Own digitising (CSV files) | Training and testing the classifier |

🌡️ LST from the Level-2 thermal band:

```
LST (°C) = ST_B10 × 0.00341802 + 149.0 − 273.15
```

☁️ Clouds, dilated clouds and cloud shadows are masked with the QA_PIXEL bits 1, 3 and 4.

---

## 🚀 How to run

You need two things for every option:

1. 🔑 **A Google Earth Engine account and your own registered Cloud project** (free for noncommercial and research use). It is needed for all options. See `GEE_Registration_Guide.md`.
2. 📥 **This repository** on your computer or in Google Drive:
   ```bash
   git clone https://github.com/bernardofosu/AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund.git
   ```
   Or click **Code > Download ZIP** on GitHub and unzip it.

---

### 💻 Option 1: Local with Conda (recommended)

1. Install **Miniconda** or **Anaconda**.
2. Open the Anaconda Prompt (Windows) or a terminal (macOS, Linux) in the repository folder and run:
   ```bash
   conda env create -f environment.yml
   conda activate dortmund-climate
   earthengine authenticate
   ```
   `earthengine authenticate` opens a browser. Sign in with the Google account registered for Earth Engine. You only do this once.
3. Open `AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund.ipynb` in **VS Code** or **Jupyter** and select the `dortmund-climate` environment as the kernel.
4. Change the settings in the table **"Change these before running"** below, then run the cells **from the top, in order**.

> ⚠️ Install the geospatial packages (`geopandas`, `pyogrio`, `pyproj`, `rasterio`, `shapely`) **with conda only**. Mixing `pip install` and `conda install` for these packages breaks GDAL and PROJ. See `Troubleshooting_Notes_GEE_VSCode.md` if you get a "PROJ data files" error.

### 💻 Option 2: Local with pip (without Conda)

1. Install **Python 3.12**.
2. In the repository folder:
   ```bash
   python -m venv .venv
   # Windows:      .venv\Scripts\activate
   # macOS/Linux:  source .venv/bin/activate
   pip install earthengine-api geemap geopandas rasterio scikit-learn numpy pandas scipy matplotlib python-dotenv ipykernel
   earthengine authenticate
   ```
3. Open the notebook and select the `.venv` interpreter as the kernel.
4. **Skip** the cell **"Set the conda paths"** at the top; it is only needed with Conda.

### ☁️ Option 3: Google Colab (nothing to install on your computer)

1. **Upload the repository folder to Google Drive**, for example as `MyDrive/AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund`. It must contain the `training_points/` folder (`bareland.csv`, `builtup.csv`, `vegetation.csv`, `water.csv`) and the `Accra/` shapefile folder with all its parts (`.shp`, `.shx`, `.dbf`, `.prj`).
2. Open the notebook in Colab: in Drive, right-click it, then **Open with > Google Colaboratory**.
3. Add a new cell at the very top and run it:
   ```python
   !pip install -q geemap earthengine-api rasterio
   from google.colab import drive
   drive.mount("/content/drive")
   ```
4. **Skip** the local-only cells: "Set the conda paths", Step 1 (local environment), Step 2's package check, and Step 3a (Google Cloud CLI).
5. Set the folder path to your Drive folder (see the table below):
   ```python
   PTS_DIR = "/content/drive/MyDrive/AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund"
   ```
6. In Step 3b, sign in before connecting:
   ```python
   ee.Authenticate()
   ee.Initialize(project="your-earth-engine-project")
   ```
7. Run the remaining cells in order.

---

### 🔧 Change these before running

After cloning, change only these settings. Everything else uses paths relative to the project folder.

| Setting | Where in the notebook | Change it to |
|---|---|---|
| 📂 `PTS_DIR = r"D:\AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund"` | Step 2 | The folder of the repository, e.g. `r"C:\Users\<you>\AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund"`, or `"/content/drive/MyDrive/AI_Based_Ecosystem_Services_Seminar_WiSe2026-27_Topic7_UGI_UHI_Accra_Dortmund"` in Colab |
| ☁️ `PROJECT_ID = "ai-ecosystem-service-2026"` | Step 3b | **Your own** Earth Engine Cloud project ID. The author's project will not work for you |
| 💾 `SOURCE_ROOT` and `BACKUP_ROOT` | Step 3c (optional) | Your own main and backup project IDs, or leave the cell commented out |
| 🐍 Environment name `dortmund-climate` | `environment.yml` and Step 1 | Keep it, or rename it in both places |

💡 **Good to know**

- The Earth Engine asset folder (`projects/<PROJECT_ID>/assets/accra`) and the `cache/` folder are created automatically for your project. The first run exports the heavy images once, so it takes longer.
- The Dortmund and Innenstadt-Ost shapefiles are found automatically in `dortmund/` and `Innenstadt-Ost shapefile/`, so keep these folder names.

---

### 🌍 Use your own study area, training points, images and year

The notebook works for other cities. Change these parts:

**1. Study area (shapefile)**
- Put your shapefile folder in the project folder, with all parts (`.shp`, `.shx`, `.dbf`, `.prj`).
- Step 4: change `SHP = Path(PTS_DIR) / "Accra" / "Accra.shp"` to your file.
- The notebook measures areas in **UTM zone 30N (`EPSG:32630`)**, which fits Ghana. For another region, replace `32630` everywhere in the notebook with the UTM zone of your area, for example `32632` for Germany (UTM 32N).

**2. Training points (CSV)**
- Put them in the `training_points/` folder: one CSV file **per class**, named after the class in lower case, e.g. `water.csv`, `vegetation.csv`.
- Each file needs at least these columns:

  | Column | Content |
  |---|---|
  | `lon` | Longitude in WGS 84 (decimal degrees) |
  | `lat` | Latitude in WGS 84 (decimal degrees) |
  | `Class` | Class code as a whole number, the same for all points in one file, e.g. 1 |

- Step 7: change `CLASSES = ["Bareland", "Builtup", "Vegetation", "Water"]` to your class names (the file names are the same in lower case), and add a colour for each class in the `colours` line. The same colours are used in Step 11 (`hex_colours`).
- Points can be digitised in QGIS or Google Earth Pro and exported as CSV.

**3. Images and year**
- **Sentinel-2 (land cover):** Step 5, `START, END = "2020-01-01", "2021-01-01"`.
- **Landsat (LST):** Step 13, `LST_START, LST_END = "2020-01-01", "2021-01-01"`.
- **Comparison maps:** Step 15b, the dates in the city table.
- **Population:** Step 16 uses WorldPop 2020. Choose the same year as your images if it is available.
- Use the **same year** for land cover, LST and population, so the data match.

> ⚠️ **After changing the area, year or training points, give the saved results new names**, or the notebook loads the old ones. Either delete the `cache/` folder and the old assets in your Earth Engine `accra` folder, or change the names in the `as_asset("...")` and `cached("...")` calls, for example `lc_2020_sk_balanced` to `lc_2023_sk_balanced`.

---

🙏 **Please keep the author credit (Bernard Ofosu) when you reuse or adapt this work.**

---

## 📚 Main methods and references

- Breiman, L. (2001). Random forests. *Machine Learning, 45*, 5–32.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.
- Roberts, D. R., et al. (2017). Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography, 40*(8), 913–929.
- Landis, J. R., & Koch, G. G. (1977). The measurement of observer agreement for categorical data. *Biometrics, 33*(1), 159–174.
- Olofsson, P., et al. (2014). Good practices for estimating area and assessing accuracy of land change. *Remote Sensing of Environment, 148*, 42–57.
- Oke, T. R. (1982). The energetic basis of the urban heat island. *Quarterly Journal of the Royal Meteorological Society, 108*, 1–24.
- Scowen, M., Athanasiadis, I. N., Bullock, J. M., Eigenbrod, F., & Willcock, S. (2021). The current and future uses of machine learning in ecosystem service research. *Science of the Total Environment, 799*, 149263.
- USGS. (2025). *How do I use a scale factor with Landsat Level-2 science products?* U.S. Geological Survey.

📄 The full reference list is in the seminar report.
