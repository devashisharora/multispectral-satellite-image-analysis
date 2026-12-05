# Multispectral Satellite Image Analysis and Feature Extraction

A Python-based remote sensing project using Sentinel-2 multispectral satellite imagery to analyse land surface features through spectral indices and image processing.

![Project Results](Images/ALL.png)

## Overview

The project uses Sentinel-2 imagery to identify and analyse:

- Vegetation
- Water bodies
- Potential built-up areas

It combines multispectral data processing, spectral analysis and computer vision techniques.

## Technologies Used

Python | NumPy | Rasterio | OpenCV | Matplotlib | Jupyter Notebook

## Dataset

- **Satellite:** Sentinel-2
- **Source:** [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/)
- **Bands:** B02, B03, B04, B8A and B11
- **Resolution:** 20 metres

## Methodology

**1. Image Processing**
- Load and process Sentinel-2 spectral bands.
- Generate true-colour and false-colour composites.

**2. Spectral Index Calculation**

- **NDVI:** Vegetation analysis  
  `(B8A - B04) / (B8A + B04)`

- **NDWI:** Water feature identification  
  `(B03 - B8A) / (B03 + B8A)`

- **NDBI:** Potential built-up area identification  
  `(B11 - B8A) / (B11 + B8A)`

**3. Feature Extraction**

Apply threshold-based classification to generate vegetation, water and built-up candidate masks.

**4. Image Processing**

Use OpenCV morphological opening to reduce isolated pixels and clean extracted masks.

## Results

The project generates:
- True-colour and false-colour composites
- NDVI, NDWI and NDBI maps
- Vegetation, water and built-up candidate masks

**Download all processed outputs:** [Google Drive – Project Outputs](https://drive.google.com/drive/folders/1c19ssQ1XtUsIRTMFA_H6WEjf2QthLMqC?usp=sharing)

## Limitations & Future Scope

- Current extraction uses fixed spectral thresholds.
- Cloud and shadow masking is not yet implemented.
- Future improvements include machine learning-based classification, land-cover mapping and multi-temporal analysis.

## Author

Devashish Arora
