# Online Demand Forecasting on Rossmann Store Sales

How should a demand forecasting model be kept up to date as new data arrives? This project compares three update strategies on weekly store sales and checks where each one drifts.

## Question

Retail demand shifts around promotions and holidays. A model trained once can go stale, and retraining or updating it costs time. This project measures how much each update strategy actually helps, both overall and in the weeks around promotions and holidays.

## Setups compared

1. **Static baseline:** trained once on an initial window and never updated.
2. **Rolling retraining:** retrained from scratch on a fixed schedule as new weeks arrive.
3. **Online learning:** updated incrementally as each new week arrives.

All three use the same features and the same forecasting task, so differences come from the update strategy alone.

## Data

- Rossmann store sales, obtained from the public GitHub repository `juniorcl/rossman-store-sales`.
- Cleaned into a weekly store table: **855 stores x 133 weeks** (2013-01-07 to 2015-07-20), with sales, open days, promotion days, state and school holiday days, calendar fields and static store features.
- **Raw and processed data are not stored in this repository** (see `.gitignore`). They are kept on Google Drive and rebuilt by the notebooks.

## Evaluation

- Overall forecast error across all test weeks.
- Error in promotion weeks and holiday weeks, where models tend to drift.
- Comparison of the three setups on the same test period.

## Repository structure

- `notebooks/` : Google Colab notebooks, numbered in the order they are run.
- `README.md` : this file.

## How to run

All notebooks are written for Google Colab (free tier is enough). Open a notebook from GitHub in Colab and run it from top to bottom. The first notebook downloads the data and builds the weekly table.

## Status

In progress. Data preparation is done; the three forecasting setups and the evaluation are being built. Results will be added here when they are ready.
