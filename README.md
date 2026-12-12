# What Is a Manual Gearbox Worth? Evidence from 24,887 Online Car Auctions

Mohamed Jahouh. Working paper, December 2026.

**Paper:** [paper.pdf](paper.pdf) (14 pages). LaTeX source: [paper.tex](paper.tex)

## Abstract

I estimate the price premium for a manual gearbox using 24,887 cars sold at one online car auction platform from 2020 to 2025, 98% of them in the US. Compared with automatics of the same model year, manuals sold for about 20% more over the period. The premium rose after 2022, from 15.3% to 22.3% in 2025 when both cars must share a model year and a year of sale. A first estimate from a standard fixed-effects model showed the premium tripling, from 9% to 30%. A specification curve across 864 specifications exposed that result as an artifact: cars sold with only one gearbox tilted the premium's path without affecting its level. The corrected premium survives repeat-sales comparisons, condition signals from listing text, double machine learning and sensitivity analysis. A causal forest, tested out of sample, finds the premium largest on older, naturally aspirated cars and on models where most buyers chose the manual. These are associations: nothing randomizes the gearbox.

## Main result

Manual premium by year of sale (%), under each comparison. Growth is in log points per year.

| Comparison | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | All years | Growth |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| First estimate: all model years | 8.8 | 10.9 | 10.3 | 18.4 | 25.5 | 30.0 | 19.5 | 4.3 |
| All model years, model family × quarter effects | 14.2 | 15.6 | 13.3 | 17.1 | 22.7 | 24.7 | 19.1 | 2.3 |
| Model years sold with both gearboxes | 17.8 | 14.5 | 11.9 | 16.6 | 23.5 | 23.9 | 18.7 | 2.2 |
| Same model year, same year of sale | 35.5 | 18.0 | 15.3 | 17.2 | 23.3 | 22.3 | 20.0 | 1.0 |
| The same, condition signals held equal | 31.1 | 16.4 | 13.8 | 16.0 | 22.2 | 21.2 | 18.7 | 1.2 |
| The same, no controls | 29.1 | 10.8 | 12.0 | 13.0 | 23.1 | 23.7 | 17.7 | 2.8 |
| Sales behind the same-year comparison | 91 | 850 | 968 | 1,321 | 1,525 | 1,561 |  |  |

![The premium by year of sale under three comparisons](figures/fig1-premium-path.png)

*Left: the premium by year of sale under three comparisons, with 95% intervals. Right: manual-only against automatic-only cars, relative to 2020.*

The first row is the estimate I started with, a fixed effect per model year, which showed the premium tripling. Model years sold with only one gearbox cannot show a premium, but their prices over time still entered the estimate of its path. Comparing a manual only with automatics of the same model year sold in the same year removes that. The paper explains how a specification curve exposed the error and which checks the corrected estimate passes.

## In this repository

| Path | Contents |
|---|---|
| `paper.tex` | The paper, with an appendix of four tables. |
| `figures/` | The four figures. |
| `tables/specification-curve.csv` | All 864 specifications of the planned specification curve, one per row: sales in the estimation sample (`n`), the premium by year of sale with its 95% interval, and growth per year in log points. |
| `tables/specification-curve-both-gearboxes.csv` | The second run of the same grid, keeping only comparison groups sold with both gearboxes. |
| `tables/*-summary.csv` | The distribution of each run's estimates. |

The option codes in the two result files:

- `sample`: `sold` sold at auction; `post_auction` sold, with post-auction deals; `final_bids` final bids, unsold cars included; `reserve_only` sold, reserve auctions only.
- `comparison`: `cell` same model and model year; `weak` same model, model year separately; `cell_year` same model year, sold the same year; `cell_engine` same model year and engine; `cell_trim` same model year and trim name; `cell_engine_trim` same model year, engine and trim name.
- `mileage`: `bands` mileage bands; `log` log mileage; `none` no mileage control.
- `controls`: `listing` listing controls; `none` no other controls; `condition` listing and condition controls.
- `restriction`: `all` all cars; `min5` model years with 5+ sales; `no_swaps` gearbox swaps removed; `min_price` price at least $5,000.

## Data and code

The data are auction results collected from public listings on one online platform. The platform is not named and the rows are not shared. The pipeline, the analysis code and its tests are in a private repository.

## Citation

Jahouh, M. (2026). What Is a Manual Gearbox Worth? Evidence from 24,887 Online Car Auctions. Working paper. https://github.com/MJahouh/manual-premium
