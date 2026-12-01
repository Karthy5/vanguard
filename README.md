# Vanguard: NYC external signals API

Vanguard combines NYC public data and live public feeds into one API. For every taxi zone and every hour, it reports the conditions that affect gig and delivery work: weather and alerts, traffic, transit disruptions, events, street closures, curb and parking rules, Citi Bike availability, and forecast trip demand.

It uses public data only. It contains no partner or user data.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karthy5/vanguard/blob/main/validate_signals_run.ipynb)

## What's in this repo

| File | What it is |
|---|---|
| `validate_signals_run.ipynb` | **Start here.** A completed validation run (Nov 30) with every result and chart included. You can read it without running anything. |
| `validate_signals.ipynb` | The latest notebook without outputs, for running it yourself. It also tests the new feature groups below. |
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

1. Put `vanguard-twin-nyc.zip` anywhere in your Google Drive.
2. Open `validate_signals.ipynb` in Google Colab.
3. Choose **Runtime → Run all** and approve the Drive sign-in. If you don't use Drive, pick the zip when the upload box appears.

The notebook sets up everything itself; nothing needs to be deployed. A full run takes about 25 minutes, most of it downloading 24 months of trip data. Re-runs keep the downloaded data, so they take about 10 minutes.

To run the API locally, unzip the project, then:

```bash
pip install -r requirements.txt
python -m vanguard.build      # trip model (24 months)
python -m vanguard.extras     # parking, transit, crashes, curb
python app.py                 # http://localhost:5000/api/v1/signals
```

## New: four more feature groups (results pending the next run)

The Nov 30 run used zone, hour, weekday, month, US federal holidays and citywide rain. The latest version adds a fifth model, **gbm+all**, with four more groups:

| Group | What it adds |
|---|---|
| NYC special days | New Year's Eve, Christmas Eve, Thanksgiving eve and Black Friday, the Marathon, Pride, St. Patrick's Day, Halloween, July 3 |
| Recent demand | Trips in the same zone at the same hour yesterday and last week, and the 7-day same-hour average. Only data at least a day old is used, so it's fair for forecasts up to 24 hours ahead. |
| Permitted-event history | NYC permitted events (about 28,000 a month) placed in each zone by police precinct: events active, closing a street, starting, and letting out |
| Borough weather | Rain, snow, snow over the last day, cold (below 25°F) and heat (above 90°F) in each zone's own borough instead of one citywide reading |

On the largest training window, the model is also refit with each group left out in turn, so the notebook shows what each group adds on its own. Run `validate_signals.ipynb` to get these numbers; they are not in the completed run above yet.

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

1. Run the latest notebook to measure the four new feature groups.
2. Keep the groups that improve accuracy, and add the winning model to the live API.
3. Run the correlation analysis on partner outcomes and log the live-only signals.
