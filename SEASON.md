# 2026-27 season scoreboard

Interim, from the hub's WIS scores (`model-evaluation/latest-forecast_scores.csv`), horizons 1-4, target weeks Oct-May. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over countries and targets; below 1 means pedro-Chronos2 is better. Teams ranked if they share at least half the widest overlap.

| comparator | ratio | shared cells | rounds | ranked |
|---|---|---|---|---|
| respicast-hubEnsemble | 0.98 | 708 | 6 |  |
| respicast-quantileBaseline | 0.68 | 708 | 6 |  |
| AbelAI-Simons297M | 1.02 | 146 | 2 | no |
| CI-ci_proto | 0.97 | 121 | 2 | no |
| DHauser-FluChronos | 1.01 | 708 | 6 | yes |
| ECDC-SARIMA | 0.70 | 626 | 6 | yes |
| ECDC-soca_simplex | 0.65 | 689 | 6 | yes |
| ISI-GLEAM | 0.62 | 29 | 1 | no |
| ISI-LightGBM | 0.89 | 708 | 6 | yes |
| ISI-RespiVAR | 0.83 | 696 | 6 | yes |
| ISI-Respiro | 1.00 | 579 | 6 | yes |
| ISI-TriFM | 1.02 | 41 | 1 | no |
| IceLab-EDM | 0.89 | 707 | 6 | yes |
| ItaLuxColab-EpiEKF | 0.68 | 378 | 6 | yes |
| ItaLuxColab-EpiNetEKF | 0.83 | 363 | 6 | yes |
| NDP-v1 | 0.78 | 110 | 1 | no |
| QMUL-ARIMA | 0.74 | 294 | 6 | no |
| QMUL-SEIR | 0.68 | 253 | 6 | no |
| QMUL-SEIR_agumented | 0.68 | 214 | 6 | no |
| RIVM-KFdlm | 0.66 | 372 | 6 | yes |
| UMass-axial_r2 | 0.77 | 233 | 3 | no |
| fluxengine-chronos2 | 0.96 | 8 | 2 | no |
| fluxengine-triad | 0.84 | 18 | 6 | no |
| safinea-PRFM | 0.56 | 699 | 6 | yes |

By round, vs respicast-hubEnsemble:

| round | ratio | cells |
|---|---|---|
| 2026-10-28 | 1.00 | 154 |
| 2026-11-04 | 1.00 | 158 |
| 2026-11-11 | 0.91 | 157 |
| 2026-11-18 | 0.97 | 118 |
| 2026-11-25 | 0.94 | 79 |
| 2026-12-02 | 1.07 | 42 |
