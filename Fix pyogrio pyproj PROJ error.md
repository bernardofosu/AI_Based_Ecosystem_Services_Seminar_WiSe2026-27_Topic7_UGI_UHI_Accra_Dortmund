# 🛠️ Fix: geopandas cannot read shapefiles (pyogrio / pyproj PROJ error)

Environment: `dortmund-climate` (conda, Python 3.12), Windows, VS Code
Date solved: 30 November 2026

---

## ❌ The problem

`gpd.read_file(SHP)` failed with:

```
ValueError: Could not correctly detect PROJ data files installed by pyogrio wheel
```

and pyproj warned:

```
UserWarning: pyproj unable to set PROJ database path.
```

Other signs:

- `pip uninstall pyogrio` said `pyogrio None` and `no RECORD file was found`
- `pyogrio.__version__` did not exist
- `conda install ...` said `All requested packages already installed`, but nothing changed

## 🔍 The cause

**pyogrio and pyproj were installed twice in the same folder: once with pip and once with conda.**

The two copies mixed in `site-packages`. Each reinstall left the other tool's files behind, so neither pip nor conda could repair the package.

How to recognise it: a folder ending in **`.libs`** (for example `pyogrio.libs`, `pyproj.libs`) exists only in **pip** installs. If you see it in a conda environment, the package is mixed.

The code was fine. Only the environment was broken.

---

## ✅ The solution

Open the terminal and activate the environment:

```powershell
conda activate dortmund-climate
```

### 1. Find all copies of the package

```powershell
python -c "import site,glob;[print(p) for s in site.getsitepackages() for p in glob.glob(s+'/pyogrio*')]"
```

### 2. Delete every folder it lists (by hand)

```powershell
Remove-Item -Recurse -Force "C:\Users\ofosu\anaconda3\envs\dortmund-climate\Lib\site-packages\pyogrio"
Remove-Item -Recurse -Force "C:\Users\ofosu\anaconda3\envs\dortmund-climate\Lib\site-packages\pyogrio-0.13.0.dist-info"
Remove-Item -Recurse -Force "C:\Users\ofosu\anaconda3\envs\dortmund-climate\Lib\site-packages\pyogrio.libs"
```

### 3. Reinstall cleanly with conda only

```powershell
conda install -c conda-forge --force-reinstall pyogrio
```

### 4. Repeat steps 1 to 3 for pyproj

```powershell
python -c "import site,glob;[print(p) for s in site.getsitepackages() for p in glob.glob(s+'/pyproj*')]"

Remove-Item -Recurse -Force "C:\Users\ofosu\anaconda3\envs\dortmund-climate\Lib\site-packages\pyproj"
Remove-Item -Recurse -Force "C:\Users\ofosu\anaconda3\envs\dortmund-climate\Lib\site-packages\pyproj-3.8.0.dist-info"
Remove-Item -Recurse -Force "C:\Users\ofosu\anaconda3\envs\dortmund-climate\Lib\site-packages\pyproj.libs"

conda install -c conda-forge --force-reinstall pyproj
```

### 5. Check

```powershell
python -c "import pyogrio; print(pyogrio.__version__)"
python -c "import pyproj; print(pyproj.datadir.get_data_dir())"
```

Fixed when:

- no `.libs` folder is listed any more
- a version number is printed and there is no warning
- the pyproj path ends in `dortmund-climate\Library\share\proj`

### 6. Restart the notebook kernel

Click **Restart** in VS Code and run the notebook from the top.

---

## 💡 Lessons

| Rule | Why |
|---|---|
| In a conda environment, install geospatial packages with **conda-forge only** | pip wheels bring their own GDAL and PROJ files, which clash with conda's |
| Never run `pip install geopandas`, `pyogrio`, `pyproj`, `fiona`, `shapely` or `rasterio` in a conda environment | Same reason |
| A `<name>.libs` folder in a conda environment means a pip copy | Quick way to spot the problem |
| If conda says "already installed" but the error stays, delete the folders by hand | Conda does not repair files it did not install |

### Emergency workaround (if there is no time to fix)

Read shapefiles with fiona instead of pyogrio:

```powershell
conda install -c conda-forge fiona
```

```python
aoi_gdf = gpd.read_file(SHP, engine="fiona")
```

---

## 🔁 Related fix: new Earth Engine project

After changing `PROJECT_ID`, the notebook could not create the asset folder:

```
EEException: Asset 'projects/ai-ecosystem-service-2026/assets' does not exist
```

Solution:

1. Register the project for Earth Engine: code.earthengine.google.com/register (noncommercial use)
2. In the Earth Engine Code Editor, select the project and open the **Assets** tab once
3. Create the folder **`accra`** (lowercase), or let the notebook create it
4. Restart the kernel and run again

`PROJECT_ID` must be the exact **Project ID** from Google Cloud, not the project name.