# Multispectral Satellite Image Analysis and Feature Extraction

A Python-based remote sensing project using Sentinel-2 multispectral satellite imagery to analyse land surface features across the **Indore region, Madhya Pradesh, India**, through spectral indices and image processing techniques.

![Project Results](Images/ALL.png)

## Overview

This project uses Sentinel-2 multispectral imagery to identify and analyse land surface features across the Indore region, including:

- Vegetation
- Water bodies
- Potential built-up areas

It combines multispectral data processing, spectral analysis, and computer vision techniques for satellite-based land surface analysis.

## Technologies Used

Python | NumPy | Rasterio | OpenCV | Matplotlib | Jupyter Notebook

## Dataset

- **Satellite:** Sentinel-2
- **Study Area:** Indore region, Madhya Pradesh, India
- **Source:** [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/)
- **Bands:** B02 (Blue), B03 (Green), B04 (Red), B8A (NIR), B11 (SWIR)
- **Spatial Resolution:** 20 metres

## Methodology

### 1. Image Processing

- Loaded and processed Sentinel-2 multispectral bands.
- Generated true-colour and false-colour composites.

### 2. Spectral Index Calculation

Calculated three spectral indices for land surface feature analysis:

- **NDVI – Normalized Difference Vegetation Index:** Vegetation analysis

  `(B8A - B04) / (B8A + B04)`

- **NDWI – Normalized Difference Water Index:** Water feature identification

  `(B03 - B8A) / (B03 + B8A)`

- **NDBI – Normalized Difference Built-up Index:** Potential built-up area identification

  `(B11 - B8A) / (B11 + B8A)`

### 3. Feature Extraction

Applied threshold-based classification to generate vegetation, water, and potential built-up area masks.

### 4. Morphological Processing

Used OpenCV morphological opening to reduce isolated pixels and clean the extracted feature masks.

## Results

The project generates the following outputs:

- True-colour and false-colour satellite composites
- NDVI, NDWI, and NDBI spectral index maps
- Vegetation, water, and potential built-up area masks

**Download processed outputs:** [Google Drive – Project Outputs](https://drive.google.com/drive/folders/1c19ssQ1XtUsIRTMFA_H6WEjf2QthLMqC?usp=sharing)

## Limitations and Future Scope

- Current feature extraction relies on fixed spectral thresholds.
- Cloud and shadow masking has not yet been implemented.
- Future improvements include machine learning-based classification, land-cover mapping, and multi-temporal satellite image analysis.

## Author

**Devashish Arora**  
[GitHub](https://github.com/devashisharora)
