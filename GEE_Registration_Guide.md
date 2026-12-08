# 🌍 Google Earth Engine (GEE) Registration Guide

## 🎯 1. Purpose

This guide documents how to register an existing Google Cloud project for non-commercial Google Earth Engine access, configure the appropriate usage tier, and connect Earth Engine to Python through VS Code or Google Colab.

---

## 🔗 2. Registration links

| Link | Address |
|---|---|
| 📝 **Main registration page** | https://code.earthengine.google.com/register |
| ☁️ **Google Cloud Earth Engine registration page** | https://console.cloud.google.com/earth-engine/configuration/register |
| 📘 **Official Google documentation** | https://developers.google.com/earth-engine/guides/access |
| 📊 **Non-commercial quota information** | https://developers.google.com/earth-engine/guides/noncommercial_tiers |

---

## 🛠️ 3. Registration procedure

### 1️⃣ Step 1: Create or select a Google Cloud project

1. Sign in to your Google account.
2. Open Google Cloud Console.
3. Create a new project or select an existing project.
4. Record the Google Cloud **Project ID**.

📌 **Project used:** `stone-facility-439622-h9`

### 2️⃣ Step 2: Enable the Earth Engine API

1. Open Google Cloud Console.
2. Select your project.
3. Navigate to **APIs & Services**.
4. Search for **Google Earth Engine API**.
5. Click **Enable**.

💻 Alternatively, run:

```
gcloud services enable earthengine.googleapis.com --project=YOUR_PROJECT_ID
```

### 3️⃣ Step 3: Register the project

1. Open the Earth Engine registration page.
2. Select your existing Google Cloud project.
3. Choose **non-commercial** registration.
4. Select your organisation type.

🏫 **Selection used:** Public or private academic institution (including department, staff, students).

### 4️⃣ Step 4: Complete non-commercial eligibility

The following selections were used:

| Registration question | Selection |
|---|---|
| 🏛️ Academic institution | TU Dortmund University |
| 💰 Receive commercial or government payments for Earth Engine applications/data? | No |
| 🔬 Intended use | Scientific research |
| 🗺️ Geographic scope | Regional |
| 📄 Previously published work using Earth Engine on this topic? | No |

❓ **Research question:**

> How can satellite remote sensing and machine learning be used to map and analyse land-cover dynamics and urban environmental conditions to support climate-sensitive green infrastructure planning in Greater Accra, Ghana?

Click **Check eligibility** to proceed. ✅

### 5️⃣ Step 5: Select a non-commercial quota tier

Google provides three non-commercial tiers:

| Tier | Monthly compute | Requirement |
|---|---|---|
| 🌱 **Community** | 150 EECU-hours | No billing account required |
| 🤝 **Contributor** | 1,000 EECU-hours | Requires an active billing account |
| 🚀 **Partner** | 100,000 EECU-hours | Requires a separate application and approval |

🏷️ **Tier selected: Community**

**Reason:** the project was registered without associating a billing account.

> 💡 **Note:** Earth Engine non-commercial usage is not charged under these tiers. Other Google Cloud services may incur charges if enabled and used.

### 6️⃣ Step 6: Describe your research

Describe the work as academic research involving:

- 🛰️ Satellite remote sensing
- 🗺️ Land-cover classification
- 🌲 Random Forest machine learning
- 📡 Landsat and Sentinel-2 imagery
- 🧭 GIS and environmental analysis
- 🌳 Climate-sensitive green infrastructure planning

Submit the registration. 📨

---

## ✅ 4. Verify successful registration

After registration, open:

https://console.cloud.google.com/earth-engine/configuration

Confirm the following:

- ✔️ Project is registered for non-commercial use.
- ✔️ Community tier is active.
- ✔️ EECU usage monitoring is available.
- ✔️ The Earth Engine API is enabled.

The registration confirmation should indicate:

> 🎉 **Your project is now registered for non-commercial use.**

📅 The project used in this setup showed a non-commercial eligibility expiry date of **8 May 2028**.

---

## 🗂️ 5. Our Google Cloud projects

| Project name | Project ID | Project number | Earth Engine status |
|---|---|---|---|
| My First Project | `stone-facility-439622-h9` | 1083203873859 | ✅ Registered (Community tier), **used in the notebook** |
| My First Project | `seraphic-music-452922-a5` | 340111294285 | ⚠️ Registered, monthly compute quota used up (restricted mode, slower) |
| Default Gemini Project | `gen-lang-client-0248302817` | 55434012160 | ❌ Not registered |
| Streamlit Project | `streamlit-project-440010` | 207090214534 | ❌ Not registered |
| Streamlit with Firebase | `streamlit-with-firebase` | 373799153554 | ❌ Not registered |
| streamlitApp | `streamlitapp-f3b1d` | 918229267286 | ❌ Not registered |
| tutorial-sheets | `tutorial-sheets-439622` | 412035737443 | ❌ Not registered |

> ⚠️ Two projects are both called **"My First Project"**. Always select by **ID**, never by name.

### 🔀 How to select or switch a project

**In the notebook:** change one line in the connection cell and run it again:

```python
PROJECT_ID = "stone-facility-439622-h9"
```

**In Google Cloud Console:**

1. Click the **project picker** at the top (next to the Google Cloud logo).
2. Open the **All** tab.
3. Click the project with the correct **ID**.

> 💡 Each project has its **own monthly compute quota**. If one project enters restricted mode, switching to another registered project gives fresh compute.

---

## 🐍 6. Connect Google Earth Engine to Python

### 📦 Install the required packages

For a Conda environment:

```
conda activate geoai-accra
```

Then install:

```
pip install earthengine-api geemap geopandas
```

### 🔐 Authenticate and initialise Earth Engine

For VS Code or a local Jupyter notebook:

```python
import ee
import geemap

PROJECT_ID = "stone-facility-439622-h9"

ee.Authenticate()
ee.Initialize(project=PROJECT_ID)

print("Connected to Google Earth Engine")
```

For subsequent sessions, if authentication remains valid:

```python
ee.Initialize(project=PROJECT_ID)
```

### 🧪 Verify the connection

Expected output:

```
Connected to Google Earth Engine
```

---

## ⚖️ 7. Important distinction: Colab and VS Code

| Platform | File paths |
|---|---|
| ☁️ **Google Colab** | Google Drive paths such as `/content/drive/MyDrive/` |
| 💻 **Local VS Code** | Windows paths such as `D:/AI for Ecosystem/` |

The Python environment and file paths must match the platform being used.

For local VS Code, select the appropriate Jupyter kernel:

`geoai-accra (Python 3.11.18)`

---

## 📋 8. Final registration checklist

- [x] ☁️ Google Cloud project created
- [x] 🔌 Earth Engine API enabled
- [x] 🏫 Academic institution selected
- [x] 📝 Non-commercial eligibility completed
- [x] 🌱 Community tier selected
- [x] ✅ Project registered successfully
- [x] 🧪 Earth Engine connection tested successfully
- [x] 🐍 Python environment configured in VS Code

---

## 📚 9. Official references

1. Google Earth Engine: Access. https://developers.google.com/earth-engine/guides/access
2. Google Earth Engine: Non-commercial tiers. https://developers.google.com/earth-engine/guides/noncommercial_tiers
3. Google Earth Engine: Transition to Cloud projects. https://developers.google.com/earth-engine/guides/transition_to_cloud_projects

---

🏁 **Conclusion:** The Google Cloud project is successfully registered for non-commercial Google Earth Engine access and has been connected to the local Python environment.
