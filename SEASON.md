# 2026-27 season scoreboard

Interim, from the hub's WIS scores (`model-evaluation/latest-forecast_scores.csv`), horizons 1-4, target weeks Oct-May. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over countries and targets; below 1 means pedro-Chronos2 is better. Teams ranked if they share at least half the widest overlap.

| comparator | ratio | shared cells | rounds | ranked |
|---|---|---|---|---|
| respicast-hubEnsemble | 0.96 | 536 | 5 |  |
| respicast-quantileBaseline | 0.69 | 536 | 5 |  |
| AbelAI-Simons297M | 1.04 | 70 | 1 | no |
| CI-ci_proto | 0.92 | 35 | 1 | no |
| DHauser-FluChronos | 1.03 | 536 | 5 | yes |
| ECDC-SARIMA | 0.69 | 472 | 5 | yes |
| ECDC-soca_simplex | 0.66 | 520 | 5 | yes |
| ISI-LightGBM | 0.88 | 536 | 5 | yes |
| ISI-RespiVAR | 0.85 | 524 | 5 | yes |
| ISI-Respiro | 1.00 | 434 | 5 | yes |
| IceLab-EDM | 0.91 | 536 | 5 | yes |
| ItaLuxColab-EpiEKF | 0.65 | 285 | 5 | yes |
| ItaLuxColab-EpiNetEKF | 0.83 | 271 | 5 | yes |
| NDP-v1 | 0.79 | 107 | 1 | no |
| QMUL-ARIMA | 0.76 | 223 | 5 | no |
| QMUL-SEIR | 0.66 | 188 | 5 | no |
| QMUL-SEIR_agumented | 0.65 | 161 | 5 | no |
| RIVM-KFdlm | 0.64 | 279 | 5 | yes |
| UMass-axial_r2 | 0.73 | 106 | 2 | no |
| fluxengine-chronos2 | 0.99 | 8 | 2 | no |
| fluxengine-triad | 0.99 | 14 | 5 | no |
| safinea-PRFM | 0.58 | 528 | 5 | yes |

By round, vs respicast-hubEnsemble:

| round | ratio | cells |
|---|---|---|
| 2026-10-28 | 1.00 | 156 |
| 2026-11-04 | 1.00 | 153 |
| 2026-11-11 | 0.92 | 115 |
| 2026-11-18 | 0.98 | 77 |
| 2026-11-25 | 0.93 | 35 |
