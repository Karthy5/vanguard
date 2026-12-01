# Vanguard: NYC external signals API

Vanguard combines NYC public data and live public feeds into one API. For every taxi zone and every hour, it reports the conditions that affect gig and delivery work: weather and alerts, traffic, transit disruptions, events, street closures, curb and parking rules, Citi Bike availability, and forecast trip demand.

It uses public data only. It contains no partner or user data.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Karthy5/vanguard/blob/main/validate_signals_run.ipynb)

## What's in this repo

| File | What it is |
|---|---|
| `validate_signals_run.ipynb` | **Start here.** A completed validation run with every result and chart included. You can read it without running anything. |
| `validate_signals.ipynb` | The same notebook without outputs, for running it yourself. |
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

## Using it with your own data

These signals are most useful joined to the outcomes a platform actually measures, such as earnings per hour, acceptance rates or wait times. Every response is keyed by **taxi zone + hour**, so those outcomes can be joined directly and the signals used as features or checked for correlation. That join stays on your side: the API never receives or stores your data.

## Next steps

The model already uses zone, hour, weekday, month, US federal holidays and the day before each holiday, plus citywide rain. These are the improvements expected to help most, roughly in order:
1. Recent-demand features: the same hour yesterday and last week in each zone.
2. Event history (NYC permitted events) by zone and hour.
3. NYC special days that aren't federal holidays, such as New Year's Eve, the Marathon and Thanksgiving week.
4. Weather by borough instead of one reading for the whole city, plus snow and extreme cold.

## License

Copyright (c) 2026 Kartick Rajen. All rights reserved. Third-party licenses are in `THIRD_PARTY_NOTICES.md` inside the zip. The data comes from NYC Open Data, NYC TLC, NWS, MTA and Citi Bike under their own public terms.
