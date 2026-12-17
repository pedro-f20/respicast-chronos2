# 2026-27 season scoreboard

Interim, from the hub's WIS scores (`model-evaluation/latest-forecast_scores.csv`), horizons 1-4, target weeks Oct-May. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over countries and targets; below 1 means pedro-Chronos2 is better. Teams ranked if they share at least half the widest overlap.

| comparator | ratio | shared cells | rounds | ranked |
|---|---|---|---|---|
| respicast-hubEnsemble | 0.98 | 867 | 7 |  |
| respicast-quantileBaseline | 0.67 | 867 | 7 |  |
| AbelAI-Simons297M | 0.94 | 230 | 2 | no |
| CI-ci_proto | 1.03 | 253 | 3 | no |
| DHauser-FluChronos | 0.99 | 867 | 7 | yes |
| ECDC-SARIMA | 0.69 | 767 | 7 | yes |
| ECDC-soca_simplex | 0.63 | 847 | 7 | yes |
| EvaBAV-Mix | 1.06 | 42 | 1 | no |
| EvaBAV-XT | 0.98 | 42 | 1 | no |
| ISI-GLEAM | 0.62 | 93 | 2 | no |
| ISI-LightGBM | 0.88 | 867 | 7 | yes |
| ISI-RespiVAR | 0.81 | 857 | 7 | yes |
| ISI-Respiro | 0.99 | 714 | 7 | yes |
| ISI-TriFM | 1.01 | 124 | 2 | no |
| IceLab-EDM | 0.84 | 864 | 7 | yes |
| ItaLuxColab-EpiEKF | 0.70 | 464 | 7 | yes |
| ItaLuxColab-EpiNetEKF | 0.84 | 449 | 7 | yes |
| NDP-v1 | 0.79 | 110 | 1 | no |
| QMUL-ARIMA | 0.78 | 361 | 7 | no |
| QMUL-SEIR | 0.61 | 313 | 7 | no |
| QMUL-SEIR_agumented | 0.69 | 262 | 7 | no |
| RIVM-KFdlm | 0.66 | 459 | 7 | yes |
| UMass-axial_r2 | 0.76 | 395 | 4 | no |
| fluxengine-chronos2 | 0.94 | 8 | 2 | no |
| fluxengine-triad | 0.73 | 22 | 7 | no |
| safinea-PRFM | 0.53 | 863 | 7 | yes |

By round, vs respicast-hubEnsemble:

| round | ratio | cells |
|---|---|---|
| 2026-10-28 | 1.00 | 150 |
| 2026-11-04 | 0.99 | 152 |
| 2026-11-11 | 0.92 | 156 |
| 2026-11-18 | 0.96 | 156 |
| 2026-11-25 | 0.92 | 122 |
| 2026-12-02 | 1.04 | 89 |
| 2026-12-09 | 1.03 | 42 |
