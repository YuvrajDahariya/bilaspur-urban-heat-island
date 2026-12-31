# Spatial Assessment of Urban Heat Island (UHI) & Land Surface Temperature Dynamics in Bilaspur, Chhattisgarh
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25821008.svg)](https://doi.org/10.5281/zenodo.25821008)

A cloud-based remote sensing study quantifying pre-monsoon **Land Surface Temperature (LST)**, **vegetation cooling efficiency (NDVI)**, and **10-year Surface Urban Heat Island (SUHI)** dynamics across **Bilaspur, Chhattisgarh** using **Google Earth Engine (GEE)** and **Python**.

---

## Key Findings

* **Strong Vegetation Cooling Effect:** Pixel-level regression across Bilaspur's summer composite reveals a strong inverse relationship between vegetation density and surface heat (**Pearson *r* = −0.89**, ***R*² = 0.79**).
* **Quantified Cooling Rate:** Linear modeling (**LST = −26.73 · NDVI + 51.4**) indicates an average surface cooling of **−2.67 °C for every +0.10 increase in NDVI**, confirming urban greening as a high-leverage heat mitigation strategy.
* **Spatial Thermal Hotspots:** Dense built-up zones and industrial/peri-urban corridors—including **City Core, Sirgitti, Tifra, Sarkanda, Uslapur, and Koni**—exhibit markedly higher surface temperatures compared to vegetated fringes and riverine corridors.
* **Persistent Nighttime SUHI (2016–2025):** Multi-year **MODIS (MOD11A2)** pre-monsoon time-series analysis demonstrates that Bilaspur's urban core (0–4 km buffer) remains consistently warmer at night than the surrounding rural reference zone (8–15 km buffer) across the entire 10-year record.

---

## Visual Outputs

### 1. Spatial Distribution of Summer LST & NDVI (Landsat 8/9, 2024–2025)
![Bilaspur Summer LST and NDVI Map](1_bilaspur_lst_ndvi_map.png)

### 2. Vegetation Cooling Effect: LST vs. NDVI Regression
![Bilaspur LST vs NDVI Cooling Effect](2_bilaspur_lst_vs_ndvi.png)

### 3. 10-Year Pre-Monsoon LST & SUHI Intensity Trend (MODIS, 2016–2025)
![Bilaspur 10-Year SUHI Trend](3_bilaspur_suhi_trend_2016_2025.png)

---

## Data Sources & Methodology

| Component | Specification |
| :--- | :--- |
| **Study Area** | Bilaspur Urban Agglomeration, Chhattisgarh, India (`22.00°N–22.17°N`, `82.06°E–82.23°E`) |
| **High-Resolution Thermal & Optical** | USGS Landsat 8 & 9 Collection 2, Level-2 (`LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2`), Pre-Monsoon (Mar–May, 2024–2025) |
| **Long-Term SUHI Time Series** | NASA MODIS Terra 8-Day LST (`MODIS/061/MOD11A2`, 1 km), Pre-Monsoon (Mar–May, 2016–2025) |
| **Pre-processing** | Cloud/cloud-shadow masking via `QA_PIXEL` bitmask, Collection 2 scale factor conversion to °C, valid-range filtering (15 °C–65 °C) |
| **SUHI Definition** | SUHI = LST<sub>Urban (0–4 km)</sub> − LST<sub>Rural (8–15 km)</sub> |
| **Tech Stack** | Google Earth Engine (Python API), Google Colab, NumPy, Matplotlib |

---

## Author

**Yuvraj Dahariya**  
M.A. Geography | UGC-NET Qualified | Urban Climate, GIS & Remote Sensing  
*Reproducible analysis workflow developed in Google Earth Engine & Google Colab.*

---

## References

* **Khan, Z. T., & Bera, D. (2019).** *Assessment of Urban Heat Island in Bilaspur City, Chhattisgarh.* Journal of Global Resources, 6(01), 189–197.
* **Gupta, P. K., Gupta, R. K., & Jayaswal, R. (2021).** *Determination of Land Surface Temperature in Relation to Changing Land-Use / Land Cover Pattern at Urban Area of Bilaspur City [CG] through Temporal Remote Sensing & GIS.* IJSR, 10(4).
* **Halder, B., & Bandyopadhyay, J. (2021).** *Evaluating the impact of climate change on urban environment using geospatial technologies in the planning area of Bilaspur, India.* Environmental Challenges, 5, 100286.
