# MedCoast auxiliary-statistics and seagrass feature plan

## Objective

Create one analysis-ready record per Coastal Blue Carbon Posidonia grid cell, enriched with native-resolution statistics from:

- sea-surface temperature (`sst`)
- Level-4 gap-free chlorophyll-a (`chlorophyll_l4`)
- Level-4 gap-free light attenuation (`transparency_l4`, variable `KD490`)

The final products will be a geometry-preserving GeoParquet file and a flat CSV suitable for statistical analysis or machine learning.

## Spatial and temporal scope

- Bounding box: `2.2–3.6° E, 39.05–40.0° N`
- Auxiliary-data years: 2016–2024 inclusive
- Annual periods: 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024
- Multi-year periods: 2016–2019 and 2020–2023
- Seagrass snapshots: 2016, 2020 and 2024
- Seagrass class: `code_level_1 = 7` (`Posidonia`)
- Seagrass spatial unit: 20 m-side `HAB-MAP-GRID` hexagon

All auxiliary products will remain on their native grids. They will not be resampled to the 20 m seagrass grid.

## Statistics

Compute these statistics from the daily observations for every native raster pixel and period:

- mean
- median
- standard deviation
- minimum
- maximum
- valid-observation count

Multi-year statistics should be calculated directly from all daily observations in the period. If equal weighting of years is required instead, that must be selected explicitly before implementation.

## Workflow

### 1. Extend reproducible downloads

Update `download.ipynb` to retrieve each auxiliary variable for every year from 2016 through 2024 using the existing bounding box.

- Keep one NetCDF file per variable and year.
- Preserve Copernicus dataset IDs and pinned versions in the provenance manifest.
- Retain dry-run size checks, resumable downloads and existing-file skipping.
- Keep the three seagrass grid GeoPackages for 2016, 2020 and 2024.

### 2. Compute native-grid statistics

Implement the processing in `analysis.ipynb` using Xarray with Dask-compatible chunking.

- Open yearly files lazily.
- Mask invalid and sentinel values before aggregation.
- Compute the nine annual and two multi-year periods.
- Retain the original latitude and longitude coordinates for each product.
- Store compact intermediate results under `data/derived/auxiliary_statistics/`, preferably as one Zarr store per variable with `period` and statistic variables.

Suggested layout:

```text
data/derived/auxiliary_statistics/
├── sst.zarr
├── chlorophyll_l4.zarr
└── transparency_l4.zarr
```

### 3. Prepare the seagrass grid

For each seagrass snapshot:

- Read only cells intersecting the common bounding box.
- Retain Posidonia class 7.
- Preserve the original grid attributes required for analysis:
  - `code_level_1`
  - `class_level_1`
  - `majority_pct`
  - `mean_bathy`
  - `confidence_score`
  - `confidence_legend`
- Add `seagrass_year` and a stable `cell_id` based on year and source feature ID.
- Calculate centroids in EPSG:3035, then transform centroid coordinates to WGS84.

### 4. Build reusable nearest-pixel lookups

Create one centroid-to-raster lookup per auxiliary product grid.

- Calculate native-pixel valid-data fractions over 2016–2024 and retain pixels meeting the 80% threshold as matching candidates.
- Match each seagrass centroid to its nearest eligible native pixel in a projected CRS, with a 3 km maximum-distance safeguard.
- Store the matched latitude index, longitude index, pixel-centre coordinates and matching distance.
- Calculate each lookup once and reuse it for every period and statistic from that product.
- Do not repeat a spatial join for every output column.

Suggested layout:

```text
data/derived/nearest_pixel_lookup/
├── sst.parquet
├── chlorophyll_l4.parquet
└── transparency_l4.parquet
```

### 5. Extract and assemble features

Use the cached lookup indices for vectorized extraction from the statistic stores. Produce columns following a consistent pattern:

```text
{variable}_{statistic}_{period}
```

Examples:

```text
sst_mean_2016
sst_std_2024
chlorophyll_l4_median_2016_2019
transparency_l4_mean_2020_2023
```

Concatenate the 2016, 2020 and 2024 seagrass snapshots into one master table. Each row represents one seagrass hexagon from one snapshot year.

### 6. Write final products

Write GeoParquet first and derive CSV from it:

```text
data/processed/seagrass_auxiliary_features.parquet
data/processed/seagrass_auxiliary_features.csv
```

- GeoParquet is the authoritative output and retains geometry and data types.
- CSV contains identifiers, seagrass attributes, centroid coordinates and auxiliary features.
- Geometry should be omitted from CSV or represented explicitly as WKT if required.

## Validation

Before accepting the outputs:

- Confirm row counts against the filtered seagrass-grid counts for each snapshot.
- Confirm all auxiliary statistics use the requested periods and native grids.
- Check SST units are degrees Celsius and chlorophyll/KD490 values are positive after masking.
- Verify valid-observation counts and missing-value rates.
- Confirm every matched source pixel passes the 80% study-period coverage threshold.
- Check nearest-pixel distances against each product's pixel spacing and reject matches beyond 3 km.
- Manually compare several extracted values with the corresponding Xarray pixels.
- Confirm multi-year means reproduce direct calculations from sampled daily data.
- Verify the CSV and GeoParquet contain identical non-geometry records.

## Efficiency principles

- Subset spatially as early as possible.
- Keep daily data in Xarray rather than converting it to tables.
- Compute statistics once and persist compact intermediates.
- Cache one nearest-neighbour lookup per native product grid.
- Use vectorized indexing rather than row-by-row loops.
- Use Parquet/Zarr during processing and export CSV only at the end.

## Deliverables

- Updated `download.ipynb` covering auxiliary years 2016–2024.
- Reproducible processing workflow in `analysis.ipynb`.
- Native-grid statistic stores for all three auxiliary variables.
- Cached nearest-pixel lookup tables.
- Final GeoParquet and CSV feature datasets.
- A short validation summary with row counts, missingness and nearest-match distances.
