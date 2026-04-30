# BI 370 — Lab Data Repository

This repository contains raw CSV datasets used in lab sections throughout the quarter.

## Branches

| Branch | Description |
|--------|-------------|
| `main` | Shared baseline data available to all sections |
| `section/01` – `section/06` | Per-section data and any section-specific files |

## Data Files

| File | Description |
|------|-------------|
| `data/cell_counts.csv` | Cell viability counts across species and treatments |
| `data/gene_expression.csv` | Fold-change and p-values for selected genes |
| `data/plant_growth.csv` | Shoot height and root length over time |
| `data/enzyme_kinetics.csv` | Reaction rates at varying substrate concentrations |
| `data/microscopy_measurements.csv` | Cell morphology measurements from microscopy |
| `data/soil_microbiome.csv` | Relative abundance of soil bacterial phyla |
| `data/pcr_results.csv` | Ct values and efficiency from qPCR runs |
| `data/body_weight_timeseries.csv` | Mouse weight over 12 weeks by diet group |
| `data/water_quality.csv` | Water chemistry from field sampling stations |
| `data/hemocytometer_counts.csv` | Manual hemocytometer cell counts |

## Downloading Data

1. Click the green **Code** button above.
2. Select **Download ZIP** — or clone with:
   ```
   git clone https://github.com/ORG/lab-data.git
   ```
3. To get only your section's branch:
   ```
   git clone --branch section/01 https://github.com/ORG/lab-data.git
   ```
