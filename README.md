# Automated_micro-section_drawing_digitalization
Scripts for automated digitalization of hand-drawn micro-sections – from preprocessing to spatial database.

# Description

This repository provides a four-step, reproducible pipeline for converting hand-drawn field micro-section drawings into GIS-ready vector layers. The workflow was developed in collaboration with the Institute of Archaeology, Czech Academy of Sciences, to accelerate the digitalization of a large number of section drawings produced during test probing. The pipeline covers image preprocessing, rectification, vectorization, and layer annotation. It is implemented in Python (3.12) and Jupyter Notebooks.

## Recommended execution order: Script1 → Script2 → Script3 → Script4

# What’s included

## Notebooks

Script1_AutoFormPreprocessor.ipynb – cleans the scanned form, isolates the region of interest (ROI), and prepares inputs for downstream steps.

Script2_AutoRectifier.ipynb – rectifies/aligns the input image using a reference SCALE shapefile.

Script3_Autovectorizer.ipynb – detects and vectorizes layer boundaries; uses a scale template for robust scale detection via template matching.

Script4_LayerAnnotator.ipynb – adds attributes/labels to vectorized layers and generates bounding boxes based on the retained annotated polygon geometries.


## Assets

The files required for scale calibration and template matching are available in the assets directory:

SCALE.shp and associated sidecar files (.shx, .dbf, .prj) – reference geometry used by Script 2 for raster rectification.

template.scale.jpg – reference image used by Script 3 for locating the printed scale bar through template matching.


## Sample data

Four sample archaeological section forms are provided in the sample_data directory to demonstrate and test the workflow.

These forms follow the standardised documentation format for which the scripts were developed. Application to other datasets may require adjustments to ROI coordinates, scale parameters, and image-processing settings.


# Requirements

Python 3.12

Jupyter / JupyterLab

# Python packages (see requirements.txt):

affine, geopandas, numpy, opencv-python, pandas, matplotlib, rasterio, shapely


## GIS visualisation and coordinate systems

The workflow uses a synthetic spatial arrangement to organise section drawings in GIS. The assigned coordinates do not represent the actual geographic locations of the excavated probes.

When visualising the generated GeoTIFFs and vector polygons in ArcGIS Pro, users are advised to set the map coordinate system to match the CRS assigned in Script 2 (EPSG:5514 in the original workflow). This helps ensure consistent display and alignment of raster and vector outputs.

If the layers appear in different locations, verify their spatial reference properties.


# Quick start

## 1) Set up the environment

- Install Python 3.12 and the packages listed in requirements.txt.

- Open the notebooks in Jupyter or JupyterLab.

## 2) Script 1 – Preprocessing

- Open Script1_AutoFormPreprocessor.ipynb.

- Configure the input and output directories.

- Use your own scanned forms or the examples provided in sample_data.

- Run the notebook to correct scan orientation, extract the relevant regions, and assign file identifiers.

## 3) Script 2 – Raster rectification

- Open Script2_AutoRectifier.ipynb.

- Configure the input and output directories and reference geometry from assets.

- Run the notebook to rectify and arrange the rasters for GIS processing.

## 4) Script 3 – Vectorisation

- Open Script3_AutoVectorizer.ipynb.

- Configure the required paths and the scale template from assets.

- Run the notebook to detect section boundaries and generate vector geometries.

## 5) Script 4 – Layer annotation

- Open Script4_LayerAnnotator.ipynb.

- Configure the input and output directories.

- Inspect the resulting geometries, assign stratigraphic unit identifiers, and export the annotated outputs.

## Note on scale: 
In Script 2, the SCALE shapefile provides the geometric reference for rectification. In Script 3, the scale template is used to locate the printed scale bar through template matching.

## Important: 
Input paths and dataset-specific parameters must be configured before execution. The scripts were developed for standardised 40 × 40 cm section drawings and may require recalibration for other documentation formats.


# Versioning and reproducibility

The workflow was developed and evaluated for a specific archaeological documentation dataset. The archived software release is available through Zenodo (see citation below).

The GitHub repository may receive subsequent documentation updates, example files, and minor maintenance improvements. Users seeking to reproduce the published workflow should refer to the software version specified in the corresponding publication.

# How to cite

If you use any part of this workflow or code, please cite the repository:

APA (software / repository):

Filip Hájek. (2026). CSTAAR/Automated_micro-section_drawing_digitalization: Updated semi-automated micro-section processing workflow (v2.0.0). Zenodo. https://doi.org/10.5281/zenodo.20732312
