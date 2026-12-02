# Sentinel-2 Analysis-Ready Data Cube from CDSE

## Overview

This repository provides a Python-based workflow for retrieving, preprocessing, and analysing Sentinel-2 Level-2A imagery from the Copernicus Data Space Ecosystem (CDSE) using xcube and xarray.

The workflow aims to facilitate forest monitoring, vegetation dynamics analysis, and multi-temporal Earth observation applications.

## Key Features

- Access Sentinel-2 Level-2A imagery from CDSE.
- Generate analysis-ready spatiotemporal data cubes.
- Perform cloud and cloud-shadow masking using the Scene Classification Layer (SCL).
- Filter observations based on valid-pixel fractions.
- Calculate eight vegetation indices: NDVI, EVI, SAVI, OSAVI, GNDVI, DVI, RVI, and GRVI.
- Extract and visualize vegetation index time series.
- Generate temporal median composites.
- Resample imagery from approximately 20 m to 30 m.
- Export analysis-ready data cubes in Zarr format.

## Workflow

```mermaid
flowchart TD
    A[CDSE Sentinel-2 L2A] --> B[Data Cube Construction]
    B --> C[Cloud Masking]
    C --> D[Quality Filtering]
    D --> E[Vegetation Indices]
    E --> F[Time Series Analysis]
    D --> G[Median Composite]
    G --> H[Spatial Resampling]
    H --> I[Vegetation Indices]
    F --> J[Zarr Export]
    I --> J
```

## Study Area

The notebook demonstrates the workflow using Sentinel-2 imagery over Gabon in the Congo Basin. The spatial extent, temporal range, and spatial resolution can be customized for other study areas.

## Requirements

- Python
- Jupyter Notebook
- xcube
- xcube_resampling
- xarray
- numpy
- matplotlib
- CDSE S3 access credentials

## Getting Started

1. Download or clone this repository.
2. Open `CreateSentinel-2AnalysisReadyCubefromCDSE.ipynb`.
3. Configure your CDSE access credentials.
4. Define your study area and temporal range.
5. Run the notebook sequentially.

## Outputs

- Cloud-masked Sentinel-2 data cubes
- Vegetation index maps
- Vegetation index time series
- Temporal median composites
- Clear-observation quality layers
- Analysis-ready Zarr datasets

## Potential Applications

- Tropical forest monitoring
- Forest disturbance and recovery analysis
- Vegetation dynamics monitoring
- Ecosystem condition assessment
- Multi-source remote sensing data integration
- Data preparation for GeoAI applications

## Resources

- [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/)
- [CDSE S3 Documentation](https://documentation.dataspace.copernicus.eu/APIs/S3.html)
- [xcube Documentation](https://xcube.readthedocs.io/)
- [xarray Documentation](https://docs.xarray.dev/)
