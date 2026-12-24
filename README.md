# ParadoxAI Lab Benchmarks — open leaderboards for physical world models

**Open benchmarks for forecasting the physical world — weather at stations, air quality in Indian cities, traffic on
real road networks, rainfall over India and the wider Earth system.** Frozen test windows, one scorer, saved forecasts,
paired significance tests, and every loss written next to every win. Anyone can submit.

Built by [ParadoxAI Lab](https://paradoxailab.com) · models and code: [paradox-world-model](https://github.com/paradoxailab/paradox-world-model) ·
weights: [huggingface.co/PARADOXAIlabs](https://huggingface.co/PARADOXAIlabs) · papers: [Zenodo](https://zenodo.org/records/24370660) ·
live app: [AtlasWeb](https://atlaswebapp.paradoxailab.com) · contact: info@paradoxailab.com

| Benchmark | What it tests | Tasks | Leaderboard |
|---|---|---|---|
| **ParadoxBench 1.2** | traffic on six road networks and daily rainfall over two Indian regions, incl. real sensor outages | 8 tasks · 4 tracks (standard, open context, dead sensors, zero-shot transfer) | [below](#paradoxbench-12-traffic-and-rainfall) |
| **PIAB v1 — Paradox India Air Benchmark** | 24 h PM2.5 at CPCB stations across India | 14 networks, 263 stations · trained and never-trained tracks | [below](#piab-v1-paradox-india-air-benchmark) |
| **Atlas World Dynamics 2025** | one year (2025) of day-ahead Earth: weather, India air, ocean waves, sea level, sunlight, soil, rivers, climate indices | 236 element × region × lead × opponent cells vs operational systems (ECMWF IFS/AIFS, NOAA GFS, CAMS, GFS-Wave, ECMWF WAM) | [below](#atlas-world-dynamics-2025) |
| **Atlas-WX 2025** | 1–7 day station weather at 8,791 stations worldwide | 810 family × opponent cells vs IFS, GFS, AIFS (raw and bias-corrected), MOS | [below](#atlas-wx-2025-station-weather-17-days) |

Our models also enter **other people's** benchmarks under their rules: [WEATHER-5K](#external-benchmarks) (submitted,
16 Dec 2026), GIFT-Eval ([submitted 19 Dec 2026](https://github.com/SalesforceAIResearch/gift-eval/pull/293)), more in the [external table](#external-benchmarks).

### Where we stand (22 Dec 2026)

- **Station weather, 1–7 days (Atlas-WX 2025, 8,791 stations worldwide):** 739 WIN, 40 TIE, 21 LOSS of 810 cells against ECMWF IFS, NOAA GFS, ECMWF AIFS (raw and bias-corrected) and MOS.
- **One model of the Earth's elements (Atlas-Earth-10M, 9.9M parameters, pre-registered 2025 test):** 155 WIN, 33 TIE, 48 LOSS of 236. Wins every cell on India next-day PM2.5, NO₂ and O₃ against CAMS; loses part of day-1 weather to bias-corrected NWP and part of ocean waves to GFS-Wave / ECMWF WAM.
- **India air quality (PIAB v1, 263 CPCB stations):** lowest MAE of every entry, ahead of TimesFM 2.5 zero-shot.
- **Traffic (ParadoxBench 1.2, six road networks):** lowest test MAE on 4 of 6 (PEMS04, PEMS07, METR-LA, PEMS-BAY) with a 0.3–0.4M-parameter model; STAEformer leads PEMS08 and TimesFM 3.0 leads PEMS03.
- **WEATHER-5K (external, 5,672 stations):** all four leads now submitted. Lowest MAE of every model on its leaderboard at 24 h, and lowest MAE on all five variables and on overall MAE at 72 h, 120 h and 168 h (overall 15.6 / 16.8 / 17.3 vs 16.4 / 17.4 / 17.8 for the best listed model). On MSE it also leads on temperature, dewpoint and sea-level pressure, but wind direction keeps overall MSE behind Informer and Pyraformer (and Mamba at 120 h and 168 h).
- **GIFT-Eval (external, Salesforce, 97 configurations):** Atlas-TS, trained from scratch per dataset, scores MASE 0.810 and CRPS 0.559 relative to Seasonal Naive. That is 4th of 15 among `deep-learning` entries on both metrics (behind xLSTM-Mixer 0.510, AugmentedFormer-Plus 0.521 and AugmentedFormer 0.525 on CRPS; ahead of PatchTST, TFT, iTransformer, DLinear, N-BEATS and DeepAR), and 158th of 204 overall, where pretrained, zero-shot and agentic foundation models lead. Pre-registered predictions: 3 held (beats Seasonal Naive, DLinear-t, and PatchTST / iTransformer / TFT), 4 failed (best deep-learning entry, beats Yug, MASE below 0.80, worse on long than short horizons). [Submitted 19 Dec 2026](https://github.com/SalesforceAIResearch/gift-eval/pull/293).
- **WeatherReal (external, Microsoft, 13,297 ISD stations, 2023, leads 6–168 h):** submitted in [microsoft/WeatherReal-Benchmark#21](https://github.com/microsoft/WeatherReal-Benchmark/issues/21) and scored with the benchmark's own `evaluate.py`.
  - Mean RMSE: t 4.117, ws 2.220, msl 7.087, c 2.891.
  - Wind speed is slightly better than ECMWF (2.251) and GFS (2.455), and cloud cover is better than ECMWF (3.319).
  - Temperature and pressure are behind every model on the board. Atlas sees station history only, with no NWP input.
- **LargeST (external, NUS, California 2019, 12→12 steps):** posted in [liuxu77/LargeST#15](https://github.com/liuxu77/LargeST/issues/15), scored with the benchmark's metric code.
  - SD average MAE/RMSE/MAPE: 18.67 / 30.53 / 12.60%. That is about 5th of 13 on MAE (the best is GWNET at 17.74) and 4th on RMSE and MAPE.
  - GBA average: 24.86 / 38.23 / 21.37%, against a best of 20.71 MAE. This run was cut off by the compute limit at 4,000 steps and had not converged.
- **fev-bench (external, AWS, 100 tasks):** Atlas-TS submitted in [autogluon/fev#271](https://github.com/autogluon/fev/pull/271) as a task-specific model.
  - Rank 61 of 74, skill score 0.264, win rate 0.209.
  - A variant that shrinks forecasts toward the last value scored worse (rank 66), so it was not submitted.

---

## How to submit

1. Run your model on the frozen test windows with the scorer of that benchmark (links in each section).
2. Open an issue in this repository titled `Submission: <model> on <benchmark>` with: the result file the scorer
   wrote, a link to code and weights, parameter count, training data, and whether any test-period data was seen.
3. We re-score from your saved forecasts, add a row, and run the paired test against the current leader.
   Zero-shot and trained-on-task entries are kept in separate columns, never mixed.

Rules that apply to everyone, including us: no tuning on test windows; one test run per pre-registered model;
losses are reported; a result without code or saved forecasts is listed as *unverified*.

---

## ParadoxBench 1.2 (traffic and rainfall)

Six California networks (PEMS03/04/07/08, METR-LA, PEMS-BAY) and IMD 0.25° daily rainfall (central India, Konkan /
Western Ghats). Scorer, windows and submission format: [`results/`](https://github.com/paradoxailab/paradox-world-model/tree/main/results) ·
full write-up: [PWM-Dyn_ParadoxBench.md](https://github.com/paradoxailab/paradox-world-model/blob/main/PWM-Dyn_ParadoxBench.md).

**Track A, clean data — test MAE (lower is better).** Specialists trained with their authors' official code on the
same windows; † stopped by wall-clock budget. TimesFM 3.0 is zero-shot (Track B).

| Network | PWM-Dyn v0.6 (ours, 0.3–0.4M) | STID | Graph WaveNet | STAEformer | TimesFM 3.0 |
|---|---|---|---|---|---|
| PEMS08 | 14.12 | 14.18 | 14.77 | **13.93**† | 14.55 |
| PEMS04 | **18.46** | 18.49 | 19.37† | 19.21† | 19.13 |
| PEMS03 | 14.34 | 15.50 | 14.70† | 15.45† | **14.15** |
| PEMS07 | **19.56** | 19.62† | 23.39† | out of memory | 20.27 |
| METR-LA | **2.92** | 3.12 | 3.05† | 3.09† | 3.40 |
| PEMS-BAY | **1.52** | 1.56† | 1.57† | 1.60† | 1.66 |

**Track G, real sensor outages** (METR-LA outage patterns replayed on 30% of sensors) — PWM-Dyn v0.7: PEMS08 18.09,
PEMS04 21.05, PEMS03 18.39, PEMS07 25.01, METR-LA 3.147, PEMS-BAY 1.959. Open for submissions — no other model has
an entry yet.

## PIAB v1 (Paradox India Air Benchmark)

24 h PM2.5 at CPCB stations: train to 2022-07-31, validation Aug–Sep 2022, test 2022-10-01 → 2023-03-31; 14 networks,
263 stations; trained and never-trained tracks; Diebold–Mariano tests with day blocks. Scorer: `atlas/delhi/score_india.py`
in [paradox-world-model](https://github.com/paradoxailab/paradox-world-model).

| Model | League MAE (µg/m³, two scorings) |
|---|---|
| Atlas-F2 (ours) | **19.66 / 19.52** |
| Atlas-F (ours) | 20.75 / 20.44 |
| Atlas-India (ours) | 20.99 / 20.86 |
| TimesFM 2.5 (zero-shot) | 22.35 / 21.93 |

Delhi winter 2024–25 operational track: Atlas-W 28.19 MAE with real forecasts as input; IITM WRF-Chem 58.75 and IMD
SILAM 71.68 (by number). **We want more entries here** — especially Indian groups and operational systems.

## Atlas World Dynamics 2025

One model of the Earth's elements, scored once on 2025 against the systems people actually use. Rules committed
before any data download ([PREREG_EARTH.md](https://github.com/paradoxailab/paradox-world-model/blob/main/atlas/PREREG_EARTH.md)).
WIN = lower MAE with Holm-adjusted p < 0.01 and a site-block bootstrap interval excluding 0.

| Element | WIN | TIE | LOSS | Opponents |
|---|---:|---:|---:|---|
| Weather (day 1) | 38 | 11 | **31** | IFS, GFS, AIFS (raw, bias-corrected), persistence, climatology |
| Air (India PM2.5, NO₂, O₃) | 28 | 2 | 0 | CAMS (raw, bias-corrected), persistence, climatology |
| Ocean | 15 | 1 | **8** | GFS-Wave, ECMWF WAM, persistence, climatology |
| Sea level | 19 | 5 | 0 | harmonic tide, tide + surge persistence |
| Sunlight | 4 | 0 | **2** | GFS DSWRF (raw, bias-corrected), persistence |
| Soil (USCRN) | 32 | 0 | 0 | GFS soil (raw, bias-corrected), persistence, climatology |
| Rivers (USA) | 4 | 0 | 0 | persistence, climatology |
| Slow indices (indicative) | 15 | 14 | **7** | damped persistence, persistence, climatology |
| **Atlas-Earth-10M (9.9M parameters)** | **155** | **33** | **48** | |

Every cell: [RESULTS.md](https://github.com/paradoxailab/paradox-world-model/blob/main/atlas/earth/results/RESULTS.md).
Untested so far: Microsoft Aurora, NVIDIA FourCastNet v2, Google FGN2 / WeatherNext. **Owners of those models (and
anyone else): send forecasts for 2025 at our stations and we score them on the same cells.**

## Atlas-WX 2025 (station weather, 1–7 days)

8,791 GHCNh stations worldwide, test year 2025, against raw and bias-corrected ECMWF IFS, NOAA GFS, ECMWF AIFS, MOS,
persistence and climatology: **739 WIN, 40 TIE, 21 LOSS** of 810 cells (10 not scorable). Losses: sea-level pressure
against bias-corrected IFS/AIFS and MOS (14), India 6-hour rain against raw IFS/GFS/AIFS (6), one dew-point cell.
Full table: [TEST_2025.md](https://github.com/paradoxailab/paradox-world-model/blob/main/atlas/wx/results/TEST_2025.md).
A 90-day live test is running, with every forecast committed publicly before its weather happens.

---

## External benchmarks

Where our models enter other groups' leaderboards, under their rules. All five entries are waiting for the maintainers' review (24 Dec 2026); the results are our own scoring with each benchmark's code.

| Benchmark | Owner | Our entry | Status |
|---|---|---|---|
| [WEATHER-5K](https://github.com/taohan10200/WEATHER-5K) | Han et al. | Atlas-5K 25M, 24 h: T 1.40, Td 1.47, wind 1.17 / 53.3°, SLP 1.47 MAE — below every model on their leaderboard at 24 h. Atlas-5K 10M, 72 h / 120 h / 168 h: lowest MAE on all five variables at every lead (overall 15.6 / 16.8 / 17.3 vs best 16.4 / 17.4 / 17.8), but higher wind-direction and overall MSE (1717 / 1806 / 1847 vs best 1631 / 1720 / 1764) | [submitted 16 Dec 2026](https://github.com/taohan10200/WEATHER-5K/issues/6); 72 h added 17 Dec; 120 h and 168 h added 20 Dec |
| [GIFT-Eval](https://github.com/SalesforceAIResearch/gift-eval) | Salesforce | Atlas-TS (deep-learning track, trained per dataset): MASE 0.810, CRPS 0.559 vs Seasonal Naive — 4th of 15 deep-learning entries, 158th of 204 overall | [submitted 19 Dec 2026](https://github.com/SalesforceAIResearch/gift-eval/pull/293) ([run notebook](https://www.kaggle.com/code/anupam16singh/gifteval-kaggle)) |
| [WeatherReal](https://github.com/microsoft/WeatherReal-Benchmark) | Microsoft | Atlas-WX (station history only): mean RMSE t 4.117, ws 2.220, msl 7.087, c 2.891 — ahead of ECMWF and GFS on wind speed, behind every model on temperature and pressure | [submitted 22 Dec 2026](https://github.com/microsoft/WeatherReal-Benchmark/issues/21) |
| [fev-bench](https://github.com/autogluon/fev) | AWS | Atlas-TS (task-specific): skill score 0.264, win rate 0.209 — rank 61 of 74 | [submitted 21 Dec 2026](https://github.com/autogluon/fev/pull/271) |
| [LargeST](https://github.com/liuxu77/LargeST) | NUS et al. | PWM-Dyn: SD MAE 18.67 / RMSE 30.53 / MAPE 12.60% — about 5th of 13 on MAE; GBA run stopped by the compute limit before converging | [submitted 22 Dec 2026](https://github.com/liuxu77/LargeST/issues/15) |

## Cite

```bibtex
@misc{paradoxailab_benchmarks_2026,
  title  = {ParadoxAI Lab Benchmarks: open leaderboards for physical world models},
  author = {Kumar, Aditya and Singh, Anupam},
  year   = {2026},
  howpublished = {\url{https://github.com/paradoxailab/atlas-benchmarks}},
  note   = {ParadoxAI Lab}
}
```

Licence: Apache-2.0 (code and tables). Data remain under their providers' licences (Caltrans PeMS, IMD, CPCB, NOAA,
ECMWF, Copernicus); scripts download them, nothing is redistributed.
