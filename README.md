# Antarctic sea-ice loss and ocean CO₂ uptake: the role of timing

Code for:

> Khan, M. A. I., Masud-Ul-Alam, M., Rahman, S. M. M., Kabir, M. Z., & Barrett, B. S. (2026). Offsetting seasonal impacts of the post-2016 Antarctic sea-ice decline on ocean carbon uptake. *Global Biogeochemical Cycles* (submitted).

The analysis isolates the direct effect of sea-ice change on air–sea CO₂ exchange in the Antarctic seasonal sea-ice zone (SIZ), 1985–2024, by comparing the flux under the observed ice with the flux under 2002–2015 ice:

ΔF = G (O − O_base)(pCO₂,air − pCO₂,sea)

where G is the gas-transfer term, O the open-water fraction and O_base its 2002–2015 monthly climatology. The effect is computed for two gap-filled pCO₂ products (CMEMS-LSCE, OceanSODA-ETHZ), BGC-Argo floats and an observation-only estimate (SOCAT v2026 and floats).

Sign convention throughout: **positive flux = CO₂ into the ocean (uptake)**.

## Contents

| Notebook | What it does | Logins needed |
|---|---|---|
| `notebooks/01_download_core_data.ipynb` | Downloads sea-ice concentration (NOAA/NSIDC CDR v6), ERA5, CMEMS-LSCE, OceanSODA-ETHZ, HadISST and atmospheric CO₂; puts everything on a common 1° grid; writes a data audit | Copernicus Marine account, CDS API key |
| `notebooks/02_download_additional_data.ipynb` | Downloads GLORYS12, EN4, SOCCOM/GO-BGC floats, SeaFlux v2023.01, OC-CCI chlorophyll, GLODAP, daily sea ice, extra ERA5 fields and ETOPO 2022 | Copernicus Marine account, CDS API key |
| `notebooks/03_prepare_additional_data.ipynb` | Turns the downloads of notebook 02 into analysis-ready files in `data/processed/` | none |
| `notebooks/04_main_analysis_and_figures.ipynb` | Downloads SOCAT v2026; computes every number in the main text and Tables 1–2; draws Figures 1–7 | none |
| `notebooks/supporting/S1–S4` | Supporting analyses and sensitivity tests (see the table below) | none |

Credentials are typed in when notebooks 01 and 02 run; nothing is stored in the code.

## How to run

1. Create free accounts at [Copernicus Marine](https://data.marine.copernicus.eu/register) and the [Climate Data Store](https://cds.climate.copernicus.eu/), and accept the licence for *ERA5 monthly averaged data on single levels*.
2. Make a project folder (on Google Drive if you use Colab) and set `PROJECT_DIR` in cell 2 of every notebook to that folder. The notebooks create `data/raw/`, `data/processed/` and `outputs/` inside it.
3. Run notebooks 01, 02, 03 and 04 in that order (**Runtime > Run all** in Colab). Downloads take several hours in total and need a few tens of GB; finished files are skipped if a session disconnects, so a notebook can simply be run again.
4. Optionally run the supporting notebooks S1–S4 after notebook 04.

The notebooks were written for Google Colab. To run them elsewhere, install the packages in `requirements.txt`, delete the two `google.colab` lines in cell 2, and point `PROJECT_DIR` to a local folder.

Confidence intervals come from resampling with a fixed random seed (42), so the results are reproducible.

## Where each result comes from

| Manuscript | Notebook | Output |
|---|---|---|
| Figures 1–7 | 04 | `outputs/b9_fig1_study_area` … `b9_fig7_floats_vs_products` (`.png` and `.pdf`) |
| Table 1 (timing model), Table 2 (2016–2024 and 2023 effects) | 04 | `outputs/b8_summary.csv`, `outputs/final_report.txt` |
| Sections 3.1–3.6 (sink and trends, seasonal reversal, zones and sectors, net effect, 2023 and 2024, observation-only estimate) | 04 | `outputs/final_report.txt`, `outputs/b9_summary.csv` |
| Section 3.7: Deng et al. (2025) comparison, attribution of flux changes, validation against floats and ships | S1 | `outputs/batch4b_report.txt` |
| Section 3.7: alternative first post-shift year (2015, 2016, 2017); Sections 3.6 and 3.8: winter mixed layer from floats and GLORYS12, under-ice floats in 2023 | S2 | `outputs/batch5_report.txt` |
| Section 3.7: resampling whole floats; CO₂ exchange through ice and air–ice flux | S3 | `outputs/batch6_report.txt` |
| Section 3.7: SeaFlux products, CMEMS and OceanSODA on common cells; record-low years; zones and shelf | S4 | `outputs/batch7_report.txt` |

Code comments and output file names still use the batch numbers under which the analysis was developed: Batch 1 = notebook 01, Batch 3 = 02, Batch 4a = 03, Batches 8–10 = 04, Batch 4b = S1, Batch 5 = S2, Batch 6 = S3, Batch 7 = S4. The supporting notebooks are the working versions of these tests, and their figures are not the manuscript figures.

## Data

All input data are public; DOIs are listed in the Open Research section and References of the article. Main sources:
NOAA/NSIDC sea-ice CDR v6 (doi:10.7265/b18j-z797);
CMEMS-LSCE (doi:10.48670/moi-00047);
OceanSODA-ETHZ (doi:10.25921/m5wx-ja34);
SeaFlux v2023.01 (doi:10.5281/zenodo.8099928);
SOCAT v2026 (doi:10.25921/8dba-fr90);
SOCCOM/GO-BGC float snapshot 2026-07-01 (doi:10.6075/J0Z320M0);
GLORYS12 (doi:10.48670/moi-00021);
ERA5 (doi:10.24381/cds.f17050d7);
NOAA GML atmospheric CO₂ (doi:10.15138/9N0H-ZH07);
ETOPO 2022 (doi:10.25921/fd45-gt74).

The data are not included in this repository; the notebooks download them from the providers.

## Licence

MIT (see `LICENSE`). Please cite the article if you use the code (see `CITATION.cff`).

## Contact

Md Masud-Ul-Alam (corresponding author), masudocndu@uga.edu
