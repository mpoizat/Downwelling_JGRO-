# Downwelling_JGRO

Code and Jupyter notebooks associated with the article:

https://doi.org/10.1029/2026JC025221

The notebooks are provided to support reproduction of the figures and analyses described in the article.

## Repository contents

| Notebook | Purpose |
|---|---|
| `Fig_insitu.ipynb` | Analysis and plotting of the in situ measurements; includes figures 3a–5b. |
| `LISST_entropy.ipynb` | LISST particle-size data processing and entropy-related calculations/plots. |
| `down_model.ipynb` | Baltic Sea reanalysis processing, identification and analysis of downwelling events, and related figures. |

## Requirements

The code uses Python and the packages listed in `requirements.txt`, including NumPy, pandas, Matplotlib, xarray, SciPy, statsmodels, cmocean, GSW and pymannkendall.

A recent Python 3 environment is recommended.

### Installation

1. Clone or download this repository.
2. (Recommended) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

3. Install the dependencies:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter lab
   ```

   Open the relevant notebook and run its cells.

## Input data

The notebooks expect input data files available in PANGAEA and Copernicus Marine Service. The data files are not included in this repository ZIP.

The filenames referenced in the notebooks include:

- `adv_2025.csv`
- `exoO2_2025.csv`
- `HOBO2025.csv`
- `lisst2025.csv`
- `reanalysis.nc`
- `mto.csv`

The `reanalysis.nc` file is a NetCDF dataset from the Copernicus Marine Service Baltic Sea Physics Reanalysis product. The notebook comments identify the product as `BALTICSEA_MULTIYEAR_PHY_003_011` and describe extraction at the location nearest to 59.82°N, 23.29°E (EPSG:4326).
The 'mto.csv' is obtained from downloading wind data from FMI website https://en.ilmatieteenlaitos.fi/download-observations for the station Raasepori Jussarö.
Obtain the required data from the relevant data providers and place each file in the expected working directory before running the corresponding notebook. Check the file paths and variable names in each notebook if your local data files are stored elsewhere.

## Reproducing the analyses

Run the notebooks in Jupyter, preferably from the repository directory so that relative input file paths resolve correctly.

- Run `Fig_insitu.ipynb` for the in situ measurement figures.
- Run `LISST_entropy.ipynb` for the LISST particle-size and entropy analysis.
- Run `down_model.ipynb` for the reanalysis-based downwelling-event analysis.

Some notebooks create intermediate CSV files during execution. Run the relevant processing cells before running later cells that load those generated files.

## Notes

- The notebooks contain local file-path references in some cells. Update these paths for your computer if necessary.
- The `requirements.txt` lists the third-party Python packages imported in the notebooks, together with Jupyter tools for running them. Python standard-library modules (for example, `math` and `glob`) do not need to be installed separately.

## Citation

If you use this code, please cite the associated article:

https://doi.org/10.1029/2026JC025221

## Contact :

If you have any questions you can contact the corresponding author of the associated paper.
