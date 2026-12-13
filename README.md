# Readme File

**Replication Package of "The Conflict Premium: Evidence on the Evolving Role of Armed Conflict in Bilateral Aid Allocation"**

Francisca Pereira  
Nova School of Business and Economics  
January 2027

## 1) Overview

This document is a guide for reproducing the results presented in the Work Project "The Conflict Premium: Evidence on the Evolving Role of Armed Conflict in Bilateral Aid Allocation".

All the code is written in **Stata**. Running `master.do` builds the panel from the raw data (except the UN Comtrade exports, which are included already transformed; see Section 3) and reproduces every table and figure in the main text and in the Appendix, except Figures 1b and A1b (see Section 5).

## 2) General folder structure

The package contains the following files and folders:

- `master.do`: sets the globals, installs the required packages and runs the do-files below, in order.
- `code/`: the Stata do-files, `01_aid_cleaning.do` to `11_lp_conflict_onset.do`: data cleaning, descriptive analysis, regressions and robustness checks (Section 4).
- `Data/`: the raw data, in one subfolder per source (`Data/*/source`), and the cleaned files produced by the code.
- `results/`: the tables (`.xls` and `.rtf`) and figures (`.png`, in `results/plots`) produced by the code.

To reproduce the results, set the global `ROOT` at the top of `master.do` to the folder where the package is saved and run `master.do`. All other paths are relative to `ROOT`.

## 3) Data sources

- **OECD Creditor Reporting System (CRS):** bilateral ODA commitments of the 33 DAC donors, in millions of US dollars at constant 2024 prices, total and by sector (humanitarian, government and civil society, economic infrastructure, debt relief), and split into grants and loans. Downloaded from the OECD Data Explorer on 23 September, 2026. Saved in `Data/Aid/source`.
- **Our World in Data, "Foreign aid given as a share of national income" (OECD DAC1):** ODA as a share of GNI of the DAC donors, used for Appendix Figure A1. Saved in `Data/Aid/source`.
- **OECD DAC Lists of ODA Recipients (1996-2024):** used to check which countries were eligible for ODA in each year. Public: <https://webfs.oecd.org/oda/DAClists/>.
- **UCDP/PRIO Armed Conflict Dataset v26.1 and UCDP Battle-Related Deaths Dataset:** used to build the conflict (25+ battle-related deaths) and war (1,000+) dummies and the number of battle-related deaths. Public, downloaded from the UCDP Dataset Download Center on 23 September, 2026. Saved in `Data/Conflict/source`.
- **World Bank World Development Indicators:** GDP per capita (constant 2015 US$, NY.GDP.PCAP.KD) and total population (SP.POP.TOTL). Public (CC BY 4.0). Saved in `Data/Recipient need/source` and `Data/Population/source`.
- **V-Dem Country-Year Dataset v16:** electoral democracy index (`v2x_polyarchy`). Public (CC BY-SA 4.0). Saved in `Data/Intitutional Framework/source`.
- **UN Comtrade:** exports from each donor to each recipient, all commodities. The original records cannot be redistributed, so the package includes only the transformed data, `Data/Commercial Ties/data_clean/exports_clean_.dta` (exports by donor, recipient and year), and `master.do` skips `06_commercial_cleaning.do` when the raw files are not in `Data/Commercial Ties/source`. To rebuild the transformed data from the raw records, download the annual bilateral exports of the 33 donors (1998-2025) from UN Comtrade and save them in `Data/Commercial Ties/source` as `TradeData_1998_2001.csv`, `TradeData_2002_2005.csv`, ..., `TradeData_2022_2025.csv` (one file per two years, because of UN Comtrade's limit on records per download).

## 4) Routines description

`master.do` runs the following do-files, in this order:

### A. Data cleaning

- `01_aid_cleaning.do`: imports the CRS commitments, sets negative commitments to zero, adds zeros for the donor-recipient-years in which the donor reported to the DAC and the recipient was eligible for ODA (Libya is treated as missing in 2000-2004), and builds the aid variables by sector and by type (grants and loans).
- `02_conflict_cleaning.do`: imports UCDP/PRIO and builds the conflict and war dummies and the battle-related deaths variable for each recipient and year.
- `03_recipient_need_cleaning.do`: imports GDP per capita from the WDI.
- `04_population_dimension.do`: imports total population from the WDI.
- `05_Institutions_cleaning.do`: imports the V-Dem electoral democracy index.
- `06_commercial_cleaning.do`: imports the donor-to-recipient exports from UN Comtrade. It only runs when the raw files are in `Data/Commercial Ties/source` (see Section 3).

### B. Analysis

- `07_Descriptive_Analysis.do`: merges the files above, builds the estimation sample (79,183 observations, 132 recipients, 4,204 dyads), and produces Table 1 and the descriptive figures of Section 3.2 and of the Appendix.
- `08_Analysis.do`: lags the controls by one year, estimates the main OLS and PPML regressions (Table 2 and Appendix Table A1), the year-by-year coefficients (Figure 3), ln(Aid + 1) (Appendix Table A5) and lagged aid (Appendix Table A9). It saves `Data/thesis_panel.dta`, which do-files 10 and 11 use.
- `09_Analysis_sectorial.do`: estimates the main equation separately for humanitarian and non-humanitarian aid and for the largest non-humanitarian sectors (Table 3 and Appendix Tables A2-A4).
- `10_robustness.do`: robustness checks: lagged conflict, grants and loans, and battle-related deaths (Appendix Tables A6-A8).
- `11_lp_conflict_onset.do`: local projections of aid after conflict onset (Appendix Figure A4).

The main specification uses dyad and donor-year fixed effects, with standard errors clustered by donor and by recipient (`reghdfe` for OLS, `ppmlhdfe` for PPML).

## 5) List of exhibits

| Exhibit | Do-file | Output file |
|---|---|---|
| Table 1 | `07_Descriptive_Analysis.do` | `summary_stats.rtf` |
| Figure 1a | `07_Descriptive_Analysis.do` | `fig1a_total_aid.png` |
| Figure 1b | see note below | `fig1c_top10_recipients.png` |
| Figure 1c | `07_Descriptive_Analysis.do` | `fig1b_change_top20.png` |
| Figure 1d | `07_Descriptive_Analysis.do` | `fig1d_sector_composition.png` |
| Figure 2a | `07_Descriptive_Analysis.do` | `fig2a_conflict_count.png` |
| Figure 2b | `07_Descriptive_Analysis.do` | `fig2b_aid_by_conflict_status.png` |
| Table 2 | `08_Analysis.do` | `mainregressions4.xls` |
| Figure 3 | `08_Analysis.do` | `conflict_impact_by_year.png` |
| Table 3 | `09_Analysis_sectorial.do` | see note below |
| Appendix Figure A1a | `07_Descriptive_Analysis.do` | `figA2a_oda_gni_dac.png` |
| Appendix Figure A1b | see note below | `top_donors_as__of_gni_flags.png` |
| Appendix Figure A2 | `07_Descriptive_Analysis.do` | `figA2_ukraine_bars.png` |
| Appendix Figure A4 | `11_lp_conflict_onset.do` | `lp_conflict_lnaid.png` |
| Appendix Table A1 | `08_Analysis.do` | `dyad_OC.xls` |
| Appendix Table A2 | `09_Analysis_sectorial.do` | `mainregressions_aid_humanit.xls` |
| Appendix Table A3 | `09_Analysis_sectorial.do` | `mainregressions_non_aid_humanit.xls` |
| Appendix Table A4 | `09_Analysis_sectorial.do` | `mainregressions_aid_govcs.xls`, `mainregressions_aid_econinfra.xls`, `mainregressions_non_aid_humanit_nodebt.xls` |
| Appendix Table A5 | `08_Analysis.do` | `log(aid+1).xls` |
| Appendix Table A6 | `10_robustness.do` | `robustness_lagged_conflict.xls` |
| Appendix Table A7 | `10_robustness.do` | `robustness_grants_loans.xls` |
| Appendix Table A8 | `10_robustness.do` | `robustness_battle_deaths.xls` |
| Appendix Table A9 | `08_Analysis.do` | `mainregressions_persistence.xls` |

**Note:** the rankings in Figure 1b and Appendix Figure A1b were drawn outside Stata, from the top-10 rankings computed in `07_Descriptive_Analysis.do` (`top_recipients.png` and `top_donors_gni.png`), to add the country flags. Table 3 brings together coefficients from Appendix Tables A2 and A3. The tables are saved in `results` and the figures in `results/plots`, except the local projections graph, which is saved in `results`.

## 6) Software

Stata 19.5, with the packages `ftools`, `reghdfe`, `ppmlhdfe`, `outreg2`, `coefplot`, `estout` and `labutil`, installed by `master.do`. No random numbers are used. Running time: 10 minutes.
