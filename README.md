# Vanguard: NYC external signals API

Vanguard combines NYC public data and live public feeds into one API. For every taxi zone and every hour, it reports the conditions that affect gig and delivery work: weather and alerts, traffic, transit disruptions, events, street closures, curb and parking rules, Citi Bike availability, and forecast trip demand.

It uses public data only. It contains no partner or user data.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karthy5/vanguard/blob/main/validate_signals_run.ipynb)

## What's in this repo

| File | What it is |
|---|---|
| `validate_signals_run.ipynb` | **Start here.** A completed validation run (Nov 30) with every result and chart included. You can read it without running anything. |
| `validate_signals.ipynb` | The latest notebook without outputs, for running it yourself. It tests the upgraded model below. |
| `vanguard-twin-nyc.zip` | The full project: the Flask API, data pipeline, models, tests and API docs (`API.md` inside). |

## Latest validation run (Nov 30, 2026)

**Verdict: PASS with warnings.** 55 checks passed, 3 warnings, 0 failed, 1 skipped.

- **Data:** the model was calibrated on **174,963,607** NYC TLC high-volume for-hire trips from Oct 2024 to Sep 2026 (24 months).
- **Sources:** all 6 public datasets built successfully, and 8 of 9 live feeds are live. Events are skipped because no Ticketmaster key is set.
- **Cross-checks:** live weather matches the National Weather Service (42.4°F vs. 43.0°F), and traffic speeds match NYC DOT exactly.
- **API:** every endpoint and field passed its checks.

The three warnings are expected and are explained below:
- No API key is set for the test run.
- The rain coefficient in the simple model is not statistically significant.
- Weather does not improve pay-per-trip forecasts.

### Model results: how far ahead of the old baseline

All results are measured on a 60-day holdout the model never saw during training.

| Training data | Trip forecast error vs. old baseline | Pay per trip |
|---|---|---|
| 1–6 months | 0–1% better | about the same |
| 12 months | **8.6% better** | 0.2% better |
| 18 months | **8.7% better** | 1.6% better |

The main points:
- **More history matters.** The upgraded model (LightGBM) only pulls ahead once it has a year or more of data.
- **Citywide weather is a weak signal.** It helps in rain hours with 18 months of data (4.1% lower error) but not reliably across training windows.

## How to run it

**Fastest: on your own computer.** Unzip `vanguard-twin-nyc.zip`, then double-click `run_local.bat` on Windows, or run `bash run_local.sh` on macOS or Linux. It installs everything, runs the full validation on all CPU cores and opens the results in your browser. The first run takes about 25–40 minutes, mostly downloading; re-runs take about 10.

**Or in Google Colab:**

1. Put `vanguard-twin-nyc.zip` anywhere in your Google Drive.
2. Open `validate_signals.ipynb` in Google Colab.
3. Choose **Runtime → Run all** and approve the Drive sign-in. If you don't use Drive, pick the zip when the upload box appears.

The notebook sets up everything itself; nothing needs to be deployed. A full run takes 60–90 minutes on free Colab (2 CPU cores), most of it downloading 36 months of trip data and training. Re-runs keep the downloaded data.

To run the API locally, unzip the project, then:

```bash
pip install -r requirements.txt
python -m vanguard.build      # trip data (36 months)
python -m vanguard.extras     # parking, transit, crashes, curb
python -m vanguard.experiments  # trains and saves the forecast model the API serves
python app.py                 # http://localhost:5000/api/v1/signals
```

## New: the strongest forecast we can build (results pending the next run)

The latest version builds the best trip forecast that public data allows, serves it live, and measures how much Solo's own live data would add on top.

| Model | Inputs | Usable live today? |
|---|---|---|
| **public** | Zone, hour, weekday, month, holidays, plus **NYC special days** (New Year's Eve, Thanksgiving week, the Marathon, Pride and others), **permitted events** (about 28,000 a month, by precinct: active, street closures, start, let-out) and **borough weather from archived forecasts** (rain onset and duration, snow, cold, heat) | **Yes.** The API now serves it as `forecast_trips_per_hr`. |
| **solo_day** | public + each zone's recent demand at least a day old | With Solo's live counts |
| **solo_hour** | public + demand in the zone and its 3 nearest zones up to the last hour | With Solo's live counts |

What makes these results trustworthy:
- **No hindsight weather.** Training uses the forecasts that existed at the time, not measured weather, because measured weather would make the backtest look better than live use.
- **No peeking.** Every model is scored on the last 60 days, which it never trains on. Tuning (a 10-setting search, with the best 3 averaged) is scored only on a separate validation slice.
- **Each group earns its place.** On the largest window, every feature group is removed in turn to measure what it adds on its own.
- **More history.** It trains on 36 months of TLC data (about 260 million trips).

**Why two tracks:** public trip data is published about two months late, so no public source can tell the API what happened an hour ago. The `solo_*` models use TLC trips as a stand-in for Solo's own live counts. The gap between `public` and `solo_hour` is what plugging Solo's data in would be worth.

Run `validate_signals.ipynb` to get these numbers. It takes 60–90 minutes on Colab, or much less on a desktop. The completed run above is from the earlier model.

## Using it with your own data: seeing the covariates

The public signals can only predict public trip counts. The bigger opportunity is to see how they move with the outcomes a platform actually measures. Here's the plan:

**1. Export outcomes by zone and hour (on your side).** A CSV with `zone` (TLC taxi zone id), `ts` (the hour, NYC local time) and any numeric outcomes, such as earnings per hour, offers, acceptance rate or wait minutes. Aggregates are enough; no worker-level rows are needed.

**2. Run the correlation tool locally.**
```bash
python -m vanguard.correlate your_outcomes.csv
```
It joins your file to the historical signals on your machine. Nothing is sent anywhere. For every outcome and signal it reports:
- **corr:** the plain correlation.
- **corr_adj:** the correlation after removing each zone's usual weekday-by-hour pattern, so "rush hour is busy" doesn't count. This is the number to trust.
- **effect:** for on/off signals (rain, snow, events, special days), how much higher or lower the outcome is when the signal is on, with a 95% interval.

The results go to `data/correlations.csv`.

**3. Start logging the live-only signals.** Traffic, transit alerts and Citi Bike have no public history. Calling `/api/v1/signals` every hour and storing the responses builds that history, so those signals can go through the same analysis after a few weeks.

**4. Confirm with a test.** Correlation shows which signals matter; an A/B test (signal-informed suggestions vs. none) shows whether acting on them improves the outcome.

## Next steps

1. Run the latest notebook to measure the upgraded models.
2. Plug Solo's live demand counts into the next-hour model, which public data can't supply.
3. Run the correlation analysis on Solo's outcomes, and log the live-only signals.
