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
| GADM v4.1 China administrative boundaries | Beijing study-area boundary | Beijing was extracted from the provincial layer. The processed boundary is included at `data/02 processed data/beijing_boundary.gpkg`. |

All datasets are aligned to a common 100 m grid in EPSG:32650 (UTM zone 50N). Common-valid masks retain pixels with valid Landsat observations, land cover and surface elevation.

The repository includes the processed Beijing boundary, the notebooks, and a residual-map figure. The original GADM file, processed raster datasets, training masks, and trained models are not included. Use the supplied boundary to run the data-preparation workflow below; `boundary_process.ipynb` is only needed to regenerate the boundary from the original GADM data.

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

### 3. Pixel RF vs. Neighborhood RF by land-cover group

The 40,000 held-out pixel-observations from eight dates in 2020 were grouped by the center pixel's land cover. Within each group, both RF models were evaluated on the same observations.

| Land-cover group | n | Pixel RF MAE (°C) | Neighborhood RF MAE (°C) | Pixel RF RMSE (°C) | Neighborhood RF RMSE (°C) | MAE reduction (%) |
|---|---:|---:|---:|---:|---:|---:|
| Cropland | 5,898 | 3.655 | 3.427 | 4.845 | 4.599 | 6.2 |
| Mosaic | 4,872 | 4.385 | 4.148 | 5.696 | 5.371 | 5.4 |
| Forest | 19,108 | 4.173 | 3.998 | 5.441 | 5.253 | 4.2 |
| Urban | 2,786 | 3.473 | 3.233 | 4.326 | 4.073 | 6.9 |
| Water | 162 | 2.816 | 2.834 | 4.196 | 4.211 | −0.6 |
| Other | 7,174 | 4.345 | 4.102 | 5.435 | 5.185 | 5.6 |

Neighborhood RF reduced MAE in **five of the six land-cover groups**. Urban pixels showed the largest proportional improvement (**6.9%**), followed by cropland (**6.2%**), other (**5.6%**), mosaic (**5.4%**) and forest (**4.2%**). Water was the only group with slightly higher MAE (**0.6%**), based on just **162 observations**.

![MAE reduction by land-cover group on the 2020 held-out samples](outputs/figures/landcover_groups_compare.png)

MAE reduction is calculated relative to Pixel RF; positive values indicate improvement by Neighborhood RF. Here, n counts pixel-observations rather than unique locations. Group sizes and date coverage differ, so the results describe prediction errors and do not establish causal effects of land cover.

### 4. Residual-map case study: 3 August 2020

On 1,327,104 common test pixels, U-Net achieved the lowest prediction error, followed by Neighborhood RF and Pixel RF.

| Model | MAE (°C) | RMSE (°C) | R² |
|---|---:|---:|---:|
| Pixel RF | 2.378 | 3.048 | 0.609 |
| Neighborhood RF | 2.234 | 2.844 | 0.659 |
| U-Net | 1.568 | 2.017 | 0.829 |

![Residuals on the shared prediction area, 3 August 2020](outputs/figures/residual_map.png)

Residuals are **observed minus predicted** LST. Red areas show where the model predicts temperatures that are too low, while blue areas show where it predicts temperatures that are too high. Colors closer to white indicate smaller prediction errors. All three maps use the same valid pixels and a shared color scale.


## Conclusion

This project demonstrates the value of spatial context for summer land surface temperature prediction in Beijing. Neighborhood RF reduced RMSE by **4.3%** compared with Pixel RF on the held-out 2020 samples, with lower MAE in five of the six land-cover groups and the largest proportional improvement in urban areas. On shared test patches, U-Net achieved **20.1% lower RMSE** than Pixel RF and the highest R², suggesting that learning spatial patterns provides additional predictive value. The 3 August 2020 case study further showed that U-Net produced smaller residuals overall, although spatially structured errors remained. Together, these results support incorporating neighborhood information and spatial learning into LST prediction, while highlighting the need to examine how performance varies with land cover, grid resolution and observation conditions.

## Folder structure

```text
.
├── .gitignore
├── README.md
├── environment.yml                    # Python environment and dependencies
├── data/
│   └── 02 processed data/
│       └── beijing_boundary.gpkg       # Processed Beijing boundary supplied in the repository
├── notebook/
│   ├── boundary_process.ipynb          # Optional: regenerate the Beijing boundary
│   ├── data_process_landsat.ipynb      # Filter, align and deduplicate Landsat data
│   ├── data_process_copernicus_landcover.ipynb  # Prepare annual land-cover maps
│   ├── data_process_copernicus_dsm.ipynb        # Prepare surface elevation data
│   ├── prepare_training_data.ipynb     # Check alignment and create valid-data masks
│   ├── train_models_modified.ipynb    # Final training and evaluation
│   └── landcover_and_residual_map.ipynb    # RF Models comparison and residual map
└── outputs/
    ├── figures/
        ├── landcover_groups_compare.png
        └── residual_map.png
```

This tree shows the files currently included on GitHub. Additional data folders are created locally during preprocessing. Model training writes generated results to `outputs/temporal_models/`, which is separate from the `output/Residual_Map/` folder containing the supplied figure.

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

- **All five notebooks in the main workflow below**: set `ROOT` to your local project folder.
- **Boundary input**: use the supplied `data/02 processed data/beijing_boundary.gpkg`. The data-processing notebooks already refer to this location through `BOUNDARY`.
- **`data_process_copernicus_dsm.ipynb`**: set `REFERENCE` to an existing `optical.tif` under `data/02 processed data/landsat_100m_deduplicated/`. Set `OUTPUT` to the same location as `DSM_PATH` in `prepare_training_data.ipynb`, creating the output folder if needed.

Run the preprocessing notebooks again after changing the project location to regenerate inventories and metadata with the correct paths.

### 3. Run the notebooks

With the supplied Beijing boundary, skip `boundary_process.ipynb` and run the following notebooks in order, executing cells from top to bottom:

1. `data_process_landsat.ipynb`
2. `data_process_copernicus_landcover.ipynb`
3. `data_process_copernicus_dsm.ipynb`
4. `prepare_training_data.ipynb`
5. `train_models_modified.ipynb` — keep `RUN_UNET=True`.
6. `notebook/landcover_and_residual_map.ipynb`

Steps 1–4 generate the processed rasters and valid-data masks. If these data already exist locally and their recorded paths are correct, start with step 5. If a completed training run and its prediction exports are already available, run only step 6.

## Next steps

- Test how different spatial grid resolutions affect model performance.
- Investigate the spatial patterns of overestimation and underestimation in the residual maps, and explain why these patterns differ between the RF models and U-Net.
- Investigate how green-space composition and layout relate to LST, as a basis for future planning scenarios.
