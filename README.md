# Landslide Susceptibility Mapping

## Setup
    pip install -r requirements.txt

Keep the notebooks in the repository root and run them from there.

## Notebooks
| Order | Notebook | Purpose | Output folder |
|---|---|---|---|
| 1 | LiDAR_DEM_Generation | 1 m DEM from ground points | results/dem |
| 2 | Interpolation_KED-LSSVR | Soil property maps | results/interpolation |
| 3 | Land-use_classification | Land-use map | results/land_use |
| 4 | FR_model | Frequency Ratio map | results/FR |
| 4 | AHP_model | AHP map | results/AHP |
| 4 | Random_Forest_Model | Random Forest map | results/RF |
| 4 | IV_CNN_Model | IV-CNN map | results/IV_CNN |
| 5 | Getis_Ord_Test | Hotspot comparison of the four maps | results/getis_ord |

Outputs of steps 1-3 are not passed on automatically: prepare the conditioning factors from them and place the rasters in data/factors.

## Data
- data/raw: LAS file, soil, land-use and landslide shapefiles, sample point CSVs, GLCM_Stack.vrt with its source rasters
- data/factors: conditioning factor GeoTIFFs, all on the same grid
- data/tables: Factor_rank.csv, Class_rank.csv, AHP_Master.csv, Landslide_FR_Master.csv

Shapefiles need their .shx, .dbf and .prj files.
