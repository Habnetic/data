# RTM Climate — ERA5-Land Total Precipitation

Provider: Copernicus Climate Change Service (C3S) / ECMWF
Dataset: ERA5-Land hourly data from 1950 to present
CDS identifier: reanalysis-era5-land
DOI: 10.24381/cds.e2161bac
URL: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land
License: CC BY 4.0
License URL: https://creativecommons.org/licenses/by/4.0/

Variable: total_precipitation (tp)
Original units: m
Encoding: accumulated precipitation
Access: CDS API

Temporal coverage:
- 1991-2020
- Hourly timestamps
- 360 monthly NetCDF files

Requested bounding box [N, W, S, E]:
[52.05, 4.00, 51.85, 4.65]

Observed grid:
- Latitude: 51.85 to 52.05
- Longitude: 4.00 to 4.60
- Resolution: 0.1 degrees
- Dimensions: 3 x 7

Acquisition evidence:
- Sampled NetCDF conversion timestamps:
  2026-02-15 to 2026-02-17
- Phase 1a implementation completed: 2026-02-26
- Exact retrieval timestamps not independently established.

Raw files:
raw/RTM/hazards/pluvial/ERA5_Land/

Acquisition script:
scripts/rtm/hazards/pluvial/01_download_era5_land_tp.py

Use:
- Derived precipitation hazard proxy for Habnetic research.
- Original precipitation data transformed by Habnetic.

Attribution:
Contains modified Copernicus Climate Change Service
information (2026).

Provenance reconstructed: 2026-11-28
