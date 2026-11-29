# Spatial Context for Land Surface Temperature Prediction in Beijing

## Project overview

This project compares a pixel-based Random Forest, a neighborhood-enhanced Random Forest, and a U-Net to estimate summer land surface temperature (LST) in Beijing. It uses Landsat 8 optical observations from 2013–2020, annual land-cover maps, and surface elevation aligned to a common 100 m grid.

**Research question:** Does incorporating spatial context improve summer LST prediction in Beijing compared with using individual pixel characteristics alone?

## Data and preprocessing

| Source | Coverage and role | Processing |
|---|---|---|
| Landsat 8 Collection 2 Level-2 (`landsat-c2-l2`) | June–August, 2013–2020. Six optical bands as predictors and surface temperature (`lwir11`) as the target. | Pixel QA, reflectance/temperature scaling, and average aggregation to 100 m, retaining cells with at least 80% jointly valid optical and temperature coverage. Deduplicate overlapping scenes from the same date and WRS path. |
| Annual ESA CCI / Copernicus land cover (`esa-cci-lc`, `lccs_class`) | 2013–2020, matched to each observation year | Nearest-neighbor resampling from approximately 300 m to the 100 m grid, preserving class codes. |
| Copernicus DEM GLO-30 (`cop-dem-glo-30`) | Static digital surface model providing surface elevation | Mosaic and average aggregation from approximately 30 m to 100 m. |
| GADM v4.1 China administrative boundaries | Beijing study-area boundary | Extract Beijing from the provincial layer. |

All datasets are aligned to a common 100 m grid in EPSG:32650 (UTM zone 50N). Common-valid masks retain pixels with valid Landsat observations, land cover and surface elevation.

## Models and experimental design

- **Pixel RF:** 13 features: six optical bands, surface elevation and six one-hot land-cover groups (cropland, mosaic, forest, urban, water, other).
- **Neighborhood RF:** the same 13 features plus neighborhood summaries for 3 × 3 and 9 × 9 windows (300 m and 900 m), giving 39 features. Continuous features use valid-data means and one-hot class means give land-cover proportions.
- **U-Net:** ResNet-18 encoder, no pretrained encoder weights, 13 input channels, and fully valid non-overlapping 32 × 32 patches (3.2 km × 3.2 km).

Data are split chronologically into **training (2013–2018), validation (2019), and testing (2020)**. Both RF models use the same sampled pixels, while U-Net uses fully valid patches. All three models are additionally evaluated at shared test locations for comparison.

## Results

### 1. Pixel RF vs. Neighborhood RF

| Model | MAE (°C) | RMSE (°C) | R² | Bias (°C) |
|---|---:|---:|---:|---:|
| Training-mean baseline | 6.861 | 8.528 | −0.141 | 2.995 |
| Pixel RF | 4.099 | 5.313 | 0.557 | 1.243 |
| Neighborhood RF | 3.893 | 5.085 | 0.594 | 1.125 |

Neighborhood RF outperformed Pixel RF, reducing RMSE by **4.3%** and increasing R² from **0.557 to 0.594**.

### 2. Comparison of all three models on shared test patches

| Model | MAE (°C) | RMSE (°C) | R² | Bias (°C) |
|---|---:|---:|---:|---:|
| Training-mean baseline | 5.334 | 6.792 | −0.142 | −2.395 |
| Pixel RF | 3.379 | 4.422 | 0.516 | −1.918 |
| Neighborhood RF | 3.198 | 4.235 | 0.556 | −1.885 |
| U-Net | 2.637 | 3.532 | 0.691 | −1.019 |

U-Net achieved the lowest MAE and RMSE and the highest R², with **20.1% lower RMSE** than Pixel RF. All three models underestimated LST on this subset, with U-Net showing the smallest bias.

### 3. Residual-map case study: 3 August 2020

On 1,327,104 common test pixels, U-Net achieved the lowest prediction error, followed by Neighborhood RF and Pixel RF.

| Model | MAE (°C) | RMSE (°C) | R² |
|---|---:|---:|---:|
| Pixel RF | 2.378 | 3.048 | 0.609 |
| Neighborhood RF | 2.234 | 2.844 | 0.659 |
| U-Net | 1.568 | 2.017 | 0.829 |

![Residuals on the shared prediction area, 3 August 2020](outputs/temporal_models/20261123_113558_955158/full_raster_test_20200803/residual_maps_20200803.png)

Residuals are **observed minus predicted** LST. Red areas show where the model predicts temperatures that are too low, while blue areas show where it predicts temperatures that are too high. Colors closer to white indicate smaller prediction errors.

## Folder structure

```text
.
├── README.md
├── environment.yml                    # Python environment and dependencies
├── notebook/
│   ├── boundary_process.ipynb          # Extract the Beijing boundary
│   ├── data_process_landsat.ipynb      # Filter, align and deduplicate Landsat data
│   ├── data_process_copernicus_landcover.ipynb  # Prepare annual land-cover maps
│   ├── data_process_copernicus_dsm.ipynb        # Prepare surface elevation data
│   ├── prepare_training_data.ipynb     # Check alignment and create valid-data masks
│   └── train_models_modified.ipynb    # Final training, evaluation and residual maps
├── data/                              # Raw and processed datasets
├── outputs/                           # Saved models, metrics, figures and presentation
└── reference/                         # Background materials
```

## How to run

### 1. Set up the environment

Run from the project root:

```bash
conda env create -f environment.yml
conda activate sds320-geoai-lst
python -m ipykernel install --user --name sds320-geoai-lst --display-name "Python (sds320-geoai-lst)"
jupyter lab
```

Select **Python (sds320-geoai-lst)** as the notebook kernel.

### 2. Configure data paths

Before running, update these paths:

- **`boundary_process.ipynb`**: set `path` to your local `gadm41_CHN.gpkg` file and `output_path` to `data/02 processed data/beijing_boundary.gpkg`.
- **All five notebooks in steps 2–6 below**: set `ROOT` to your local project folder.
- **`data_process_copernicus_dsm.ipynb`**: set `REFERENCE` to an existing `optical.tif` under `data/02 processed data/landsat_100m_deduplicated/`. Set `OUTPUT` to the same location as `DSM_PATH` in `prepare_training_data.ipynb`, creating the output folder if needed.

Run the preprocessing notebooks again after changing the project location to regenerate inventories and metadata with the correct paths.

### 3. Run the notebooks

Run the notebooks in this order, executing cells from top to bottom:

1. `boundary_process.ipynb`
2. `data_process_landsat.ipynb`
3. `data_process_copernicus_landcover.ipynb`
4. `data_process_copernicus_dsm.ipynb`
5. `prepare_training_data.ipynb`
6. `train_models_modified.ipynb` — keep `RUN_UNET=True`.

If processed data and valid-data masks are already available, run only `train_models_modified.ipynb`. Results are saved under `outputs/temporal_models/`.

## Next steps

- Analyze prediction errors across land-cover classes to identify where spatial context is most useful.
- Explore sampling strategies that better represent weather conditions where valid observations are available.
- Investigate how green-space composition and layout relate to LST, as a basis for future planning scenarios.