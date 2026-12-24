# 2026-27 season scoreboard

Interim, from the hub's WIS scores (`model-evaluation/latest-forecast_scores.csv`), horizons 1-4, target weeks Oct-May. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over countries and targets; below 1 means pedro-Chronos2 is better. Teams ranked if they share at least half the widest overlap.

| comparator | ratio | shared cells | rounds | ranked |
|---|---|---|---|---|
| respicast-hubEnsemble | 0.99 | 1024 | 8 |  |
| respicast-quantileBaseline | 0.68 | 1024 | 8 |  |
| AbelAI-Simons297M | 1.01 | 266 | 2 | no |
| CI-ci_proto | 1.07 | 412 | 4 | no |
| DHauser-FluChronos | 1.10 | 1024 | 8 | yes |
| ECDC-SARIMA | 0.69 | 901 | 8 | yes |
| ECDC-soca_simplex | 0.63 | 998 | 8 | yes |
| EvaBAV-Mix | 1.14 | 114 | 2 | no |
| EvaBAV-XT | 1.00 | 116 | 2 | no |
| ISI-GLEAM | 0.73 | 177 | 3 | no |
| ISI-LightGBM | 0.96 | 1024 | 8 | yes |
| ISI-RespiVAR | 0.79 | 1010 | 8 | yes |
| ISI-Respiro | 1.02 | 842 | 8 | yes |
| ISI-TriFM | 0.98 | 239 | 3 | no |
| IceLab-EDM | 0.93 | 1016 | 8 | yes |
| ItaLuxColab-EpiEKF | 0.78 | 549 | 8 | yes |
| ItaLuxColab-EpiNetEKF | 0.85 | 529 | 8 | yes |
| NDP-v1 | 0.79 | 110 | 1 | no |
| QMUL-ARIMA | 0.74 | 425 | 8 | no |
| QMUL-SEIR | 0.56 | 371 | 8 | no |
| QMUL-SEIR_agumented | 0.61 | 306 | 8 | no |
| RIVM-KFdlm | 0.71 | 539 | 8 | yes |
| UMass-axial_r2 | 0.84 | 544 | 5 | yes |
| fluxengine-chronos2 | 0.94 | 8 | 2 | no |
| fluxengine-triad | 0.81 | 26 | 8 | no |
| safinea-PRFM | 0.57 | 1018 | 8 | yes |

By round, vs respicast-hubEnsemble:

| round | ratio | cells |
|---|---|---|
| 2026-10-28 | 1.00 | 150 |
| 2026-11-04 | 0.99 | 152 |
| 2026-11-11 | 0.92 | 156 |
| 2026-11-18 | 0.95 | 154 |
| 2026-11-25 | 0.92 | 158 |
| 2026-12-02 | 1.05 | 132 |
| 2026-12-09 | 1.06 | 83 |
| 2026-12-16 | 1.13 | 39 |
