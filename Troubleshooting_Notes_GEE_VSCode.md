# 🛠️ Troubleshooting Notes: GEE + Random Forest Notebook in VS Code

**Setup:** Windows laptop · VS Code · conda environment `geoai-accra` (Python 3.11.18) · project folder `D:\AI for Ecosystem` · Earth Engine project `stone-facility-439622-h9`

---

## 💥 1. Kernel crashed with matplotlib (main problem)

### ❌ The error

The kernel **died** (no Python error message) every time something was drawn with **matplotlib**:

- 🗺️ Step 6: `Map.add_colorbar(...)` (geemap colourbar)
- 📊 Step 10: feature importance bar chart

### 🔍 What the Jupyter log showed

| Log line | Meaning |
|---|---|
| `Failed to get activated conda env vars` | VS Code could **not activate** the conda environment |
| `GDAL_DATA is not defined` | The environment's settings were **missing** |
| `ExitCode: 3228369023` (= `0xC06D007F`) | Windows crash: **"DLL function not found"** |

### 🧠 The cause

VS Code started the kernel **without activating** `geoai-accra`. The environment's own DLL folder (`Library\bin`) was not first on PATH, so matplotlib loaded a **library from the wrong place** (an older copy elsewhere on the laptop), could not find a function it needed, and the kernel crashed.

> 💡 **Layman view:** the program went to the wrong shelf for a tool and picked up an old version that did not fit. Starting VS Code from the activated environment points it to the right shelf.

### ✅ What we did

1. **Checked PowerShell setup:** `conda init powershell` (it was already set up)
2. **Started VS Code from the activated environment**, in a **normal** PowerShell (not as administrator):

   ```
   conda activate geoai-accra
   cd "D:\AI for Ecosystem"
   code .
   ```

3. **Trusted the folder** when VS Code asked (Restricted Mode blocks notebooks)
4. **Verified:** `CONDA_PREFIX` and `GDAL_DATA` both point inside `geoai-accra`
5. **Added a permanent check** to Step 2 that warns if `GDAL_DATA` is missing

### ⚠️ Lessons

- 🚫 Do **not** run VS Code as administrator: it opens in Restricted Mode and can cause file permission problems
- 🔁 After a kernel crash, **all variables are lost**: use **Run All** or run from the top
- 🧯 `KMP_DUPLICATE_LIB_OK` was **not** the cause; do not use it to hide problems

---

## 🌍 2. Earth Engine connection problems

### ⏳ Quota warning: "exceeded the compute quota … restricted mode"

- **Cause:** project `seraphic-music-452922-a5` used up its free monthly compute
- **Meaning:** code still runs, but **slower**
- **Fix:** switched to another project, `stone-facility-439622-h9` (each project has its own quota)

### 🚫 403 SERVICE_DISABLED

- **Cause:** Earth Engine API not enabled for the new project
- **Fix:**

  ```
  gcloud services enable earthengine.googleapis.com --project=stone-facility-439622-h9
  ```

### 📝 "Project is not registered to use Earth Engine"

- **Cause:** project not registered
- **Fix:** registered at **console.cloud.google.com/earth-engine/configuration** (Noncommercial → Academic institution → **Community tier**)

> 📘 Full steps: see `GEE_Registration_Guide.md`

> ⚠️ Two projects are both called **"My First Project"**. Always select by **ID**, never by name.

---

## ☁️ 3. Google Cloud CLI (`gcloud`)

| Attempt | Result |
|---|---|
| `!gcloud projects list` | ❌ `'gcloud' is not recognized` (not installed) |
| `conda install -c conda-forge google-cloud-sdk` | ❌ Package does **not exist for Windows** (nothing was installed) |
| `winget install Google.CloudSDK` | ✅ Installed system-wide |
| `gcloud auth login` right after | ❌ Not found, because the terminal was opened **before** installing |

- **Fix:** close and reopen VS Code / PowerShell after installing, so the new command is found
- **Note:** Earth Engine itself does **not** need `gcloud`; `ee.Initialize()` handles the connection

---

## 📍 4. Training points not found

### ❌ `Training files found: []` → `ValueError: No objects to concatenate`

- **Cause:** code searched for `TrainPts_*_raw.csv` (Colab file names), but the laptop files are `Bareland.csv`, `Builtup.csv`, `Vegetation.csv`, `Water.csv`
- **Fix:** listed the four file names directly and took the class name from the full file name

---

## 🎯 5. `geemap.ee_to_df()` failed

### ❌ `Cannot specify both 'axis' and 'index'/'columns'`

- **Cause:** this geemap version uses a pandas command that **newer pandas rejects**
- **Fix:** built the table directly:

  ```python
  features = sampled.getInfo()["features"]
  sampled_df = pd.DataFrame([f["properties"] for f in features])
  ```

- ⚠️ Limit: `getInfo()` returns max **5,000 features** (our 919 points are fine)

---

## 🗺️ 6. Map legends

### ❌ `'NoneType' object has no attribute 'comm_id'`

- **Cause:** a legend removed from the map is **closed**, and the code tried to add the same closed legend back
- **Fix:** create a **new legend every time** a layer is switched on

---

## 🔁 7. Colab → laptop changes

| Colab | Laptop (VS Code) |
|---|---|
| `drive.mount('/content/drive')` | Not needed: files in `D:\AI for Ecosystem` |
| `/content/drive/MyDrive/...` | `PTS_DIR = r"D:\AI for Ecosystem"` |
| `!pip install ...` in the notebook | Packages from `environment.yml` |
| `auth.authenticate_user()` | `earthengine authenticate` once in the terminal |
| Runtime / GPU settings | Kernel `geoai-accra` |

---

## 🗓️ 8. Small fixes

- 📅 `filterDate("2020-01-01", "2020-12-31")` **excludes 31 December** → use `"2021-01-01"` as end date
- 📚 Olofsson et al. (2014) does **not** support a random hold-out or Kappa → note rewritten honestly, Pontius & Millones (2011) added
- ⚖️ Class imbalance (Vegetation 487 vs Bareland 64) → `class_weight="balanced"` and recall compared with and without

---

## ✅ Quick checklist before running the notebook

- [ ] Normal PowerShell (not administrator)
- [ ] `conda activate geoai-accra`
- [ ] `cd "D:\AI for Ecosystem"` → `code .`
- [ ] Kernel **geoai-accra** selected
- [ ] Step 2 prints **SUCCESS** (environment active, `GDAL_DATA` set)
- [ ] Step 3b prints **Connected to Google Earth Engine**
- [ ] Run cells **from the top** (or Run All)
