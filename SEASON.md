# 2026-27 season scoreboard

Interim, from the hub's WIS scores (`model-evaluation/latest-forecast_scores.csv`), horizons 1-4, target weeks Oct-May. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over countries and targets; below 1 means pedro-Chronos2 is better. Teams ranked if they share at least half the widest overlap.

| comparator | ratio | shared cells | rounds | ranked |
|---|---|---|---|---|
| respicast-hubEnsemble | 1.00 | 376 | 4 |  |
| respicast-quantileBaseline | 0.74 | 376 | 4 |  |
| AbelAI-Simons297M | 1.06 | 35 | 1 | no |
| DHauser-FluChronos | 1.08 | 376 | 4 | yes |
| ECDC-SARIMA | 0.69 | 339 | 4 | yes |
| ECDC-soca_simplex | 0.75 | 365 | 4 | yes |
| ISI-LightGBM | 0.84 | 376 | 4 | yes |
| ISI-RespiVAR | 0.88 | 370 | 4 | yes |
| ISI-Respiro | 1.00 | 318 | 4 | yes |
| IceLab-EDM | 0.98 | 376 | 4 | yes |
| ItaLuxColab-EpiEKF | 0.61 | 203 | 4 | yes |
| ItaLuxColab-EpiNetEKF | 0.79 | 196 | 4 | yes |
| NDP-v1 | 0.82 | 81 | 1 | no |
| QMUL-ARIMA | 0.69 | 159 | 4 | no |
| QMUL-SEIR | 0.66 | 137 | 4 | no |
| QMUL-SEIR_agumented | 0.55 | 117 | 4 | no |
| RIVM-KFdlm | 0.63 | 200 | 4 | yes |
| UMass-axial_r2 | 0.77 | 37 | 1 | no |
| fluxengine-chronos2 | 1.05 | 7 | 2 | no |
| fluxengine-triad | 1.07 | 10 | 4 | no |
| safinea-PRFM | 0.64 | 370 | 4 | yes |

By round, vs respicast-hubEnsemble:

| round | ratio | cells |
|---|---|---|
| 2026-10-28 | 0.98 | 149 |
| 2026-11-04 | 0.98 | 112 |
| 2026-11-11 | 0.92 | 76 |
| 2026-11-18 | 0.98 | 39 |
