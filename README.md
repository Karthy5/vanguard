# Vanguard: NYC external signals API

Vanguard combines NYC public data and live public feeds into one API. For every taxi zone and every hour, it reports the conditions that affect gig and delivery work: weather and alerts, traffic, transit disruptions, events, street closures, curb and parking rules, Citi Bike availability, and forecast trip demand.

It uses public data only. It contains no partner or user data.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karthy5/vanguard/blob/main/validate_signals.ipynb) (run it yourself)

## What's in this repo

| File | What it is |
|---|---|
| `validate_signals_run.html` | **Start here.** The latest completed run (Dec 1) with every result and chart. Download and open in a browser. |
| `validate_signals_run.ipynb` | The earlier completed run (Nov 30), openable in Colab. |
| `validate_signals.ipynb` | The latest notebook without outputs, for running it yourself. It tests the upgraded model below. |
| `vanguard-twin-nyc.zip` | The full project: the Flask API, data pipeline, models, tests and API docs (`API.md` inside). |

## Latest validation run (Dec 1, 2026)

**Verdict: PASS with warnings.** 74 checks passed, 13 warnings, 0 failed, 1 skipped. Full output: [`validate_signals_run.html`](validate_signals_run.html) (download and open in a browser).

- **Data:** **263,509,572** NYC TLC high-volume for-hire trips, Oct 2023 to Sep 2026 (36 months).
- **Sources:** all public datasets built, and 8 of 9 live feeds are live. Events are skipped because no Ticketmaster key is set.
- **API:** every endpoint and field passed its checks.

### Model results

All results are measured on the last 60 days (Aug 1 to Sep 30, 2026), which no model trained on. Weather inputs are forecasts as they existed at the time, not measured weather.

| Model (34 months of training data) | Trip forecast error vs. old baseline |
|---|---|
| Boosted trees, calendar only | 9.7% lower |
| **Public data, tuned (served by the API)** | **14.6% lower** |
| With live demand data, day ahead | 20.6% lower |
| With live demand data, next hour (tuned) | **39.5% lower** |

**What public signals add on top of a model that already uses live demand data:**

| Forecast | Overall | In rain hours |
|---|---|---|
| Next hour | 0.6% lower error | **2.7% lower error** |
| Day ahead | 0.2% lower error | 1.1% lower error |

The main points:
- **Public data alone** beats the standard baseline by 14.6%, mostly from the better model, tuning and borough weather forecasts.
- **Live demand is the strongest signal by far.** Recent demand in the zone accounts for about 20 points on its own. TLC trips stand in for a partner's live counts here.
- **On top of a partner's own data, public signals help most in bad weather.** Weather is the one public signal that clearly earns its place.
- **Events and special days don't help yet.** Even street-closing events slightly hurt accuracy, so they are candidates to drop.
- **Pay per trip** is hard to predict from public data. Only live demand improves it, by 29%.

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

1. Drop the feature groups that don't help (events, special days) and retest.
2. Plug a partner's live demand counts into the next-hour model, which public data can't supply.
3. Run the correlation analysis on a partner's outcomes, and log the live-only signals.
