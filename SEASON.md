# 2026-27 season scoreboard

Interim, from the hub's WIS scores (`model-evaluation/latest-forecast_scores.csv`), horizons 1-4, target weeks Oct-May. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over countries and targets; below 1 means pedro-Chronos2 is better. Teams ranked if they share at least half the widest overlap.

| comparator | ratio | shared cells | rounds | ranked |
|---|---|---|---|---|
| respicast-hubEnsemble | 1.03 | 1184 | 9 |  |
| respicast-quantileBaseline | 0.71 | 1184 | 9 |  |
| AbelAI-Simons297M | 1.10 | 305 | 2 | no |
| CI-ci_proto | 1.15 | 572 | 5 | no |
| DHauser-FluChronos | 1.22 | 1184 | 9 | yes |
| ECDC-SARIMA | 0.72 | 1046 | 9 | yes |
| ECDC-soca_simplex | 0.65 | 1156 | 9 | yes |
| EvaBAV-Mix | 1.25 | 228 | 3 | no |
| EvaBAV-XT | 1.00 | 232 | 3 | no |
| ISI-GLEAM | 0.75 | 290 | 4 | no |
| ISI-LightGBM | 1.03 | 1184 | 9 | yes |
| ISI-RespiVAR | 0.82 | 1170 | 9 | yes |
| ISI-Respiro | 1.10 | 978 | 9 | yes |
| ISI-TriFM | 1.01 | 387 | 4 | no |
| IceLab-EDM | 0.99 | 1168 | 9 | yes |
| ItaLuxColab-EpiEKF | 0.84 | 629 | 9 | yes |
| ItaLuxColab-EpiNetEKF | 0.89 | 609 | 9 | yes |
| NDP-v1 | 0.79 | 110 | 1 | no |
| QMUL-ARIMA | 0.69 | 493 | 9 | no |
| QMUL-SEIR | 0.59 | 429 | 9 | no |
| QMUL-SEIR_agumented | 0.57 | 355 | 9 | no |
| RIVM-KFdlm | 0.69 | 618 | 9 | yes |
| UMass-axial_r2 | 0.94 | 696 | 6 | yes |
| fluxengine-chronos2 | 0.94 | 8 | 2 | no |
| fluxengine-triad | 0.98 | 30 | 9 | no |
| safinea-PRFM | 0.61 | 1177 | 9 | yes |

By round, vs respicast-hubEnsemble:

| round | ratio | cells |
|---|---|---|
| 2026-10-28 | 1.00 | 150 |
| 2026-11-04 | 0.99 | 152 |
| 2026-11-11 | 0.92 | 156 |
| 2026-11-18 | 0.95 | 154 |
| 2026-11-25 | 0.93 | 162 |
| 2026-12-02 | 1.10 | 172 |
| 2026-12-09 | 1.11 | 123 |
| 2026-12-16 | 1.20 | 79 |
| 2026-12-23 | 1.23 | 36 |
