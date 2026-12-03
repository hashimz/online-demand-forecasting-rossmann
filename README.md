# Online Demand Forecasting on Rossmann Store Sales

How should a demand forecasting model be kept up to date as new data arrives? This project compares ways of updating a weekly store-level forecasting model and checks where each one helps or hurts, including around promotions and holidays.

## Question

Retail demand shifts around promotions and holidays. A model trained once can go stale, but retraining or updating it has a cost. This project measures how much each update strategy actually helps, overall and in the weeks around promotions and holidays.

## Setups compared

All setups forecast each store's sales one week ahead. They use the same LightGBM model family and the same features (lagged sales, rolling means of past sales, promotion flag, holiday counts, calendar fields and static store details). Each forecast only uses information from weeks before the forecast week.

1. **Static baseline:** trained once on weeks 9 to 81, never updated.
2. **Rolling retraining:** retrained from scratch every week on all weeks seen so far.
3. **Online update, adding trees:** the static model is kept, and after each week is observed a few new trees fitted on the most recent weeks are added. Run once with untuned settings (10 trees, last 8 weeks) and once with settings chosen on validation weeks (3 trees, last 4 weeks).
4. **Online update, store correction:** the static model is kept, and a per-store correction factor is learned online as a smoothed average of actual-to-forecast sales ratios.

## Data

- Rossmann store sales, obtained from the public GitHub repository `juniorcl/rossman-store-sales`.
- Cleaned into a weekly store table: **855 stores x 133 weeks** (2013-01-07 to 2015-07-20). Of the 1,115 stores, 855 were kept: stores with a six-month gap in their records, a week with no open days, or a zero-sales or very short week were removed.
- **Raw and processed data are not stored in this repository** (see `.gitignore`). They are rebuilt by the notebooks and kept on Google Drive.

## Evaluation design

- Weeks 1 to 8 only build the lag features. Weeks 9 to 81 are the initial training period.
- The 52 **test weeks** (weeks 82 to 133, 2014-07-28 to 2015-07-20) are forecast one week at a time.
- Online settings were chosen on **validation weeks 60 to 81**, which come before the test period. The test weeks were not used to choose settings.
- The first online run used untuned settings and was run before tuning. It is kept in the results.
- Metric: WAPE, total absolute error divided by total sales (lower is better).

## Results

WAPE (%) on the 52 test weeks:

| Group | Static | Rolling (weekly) | Online, first guess | Online, tuned | Store correction |
|---|---|---|---|---|---|
| All test weeks | 6.14 | **5.81** | 6.82 | 6.47 | 6.32 |
| Promotion weeks | 5.73 | **5.47** | 6.43 | 6.02 | 5.93 |
| Non-promotion weeks | 6.85 | **6.38** | 7.48 | 7.23 | 6.97 |
| State-holiday weeks | 6.68 | **6.54** | 8.62 | 7.47 | 7.04 |
| Week after a state holiday | 6.16 | **5.74** | 6.40 | 6.18 | 6.43 |

Difference from the static baseline in WAPE points (negative means better than static), with a 95% interval from resampling the 855 stores 500 times:

| Group | Rolling | Online, tuned | Store correction |
|---|---|---|---|
| All test weeks | -0.33 (-0.36 to -0.31) | +0.32 (0.30 to 0.35) | +0.18 (0.16 to 0.19) |
| State-holiday weeks | -0.15 (-0.19 to -0.09) | +0.79 (0.72 to 0.85) | +0.35 (0.32 to 0.38) |

### Findings

- Weekly retraining beat the static baseline in every group, with the smallest gain in state-holiday weeks.
- Both online update methods were slightly worse than the static baseline overall, and the tree-adding update was clearly worse in state-holiday weeks.
- A possible explanation, not tested here, is that the lag and rolling-mean features already let the model follow each store's recent level, so extra online corrections mostly react to noise.

### Limitations

- A single 52-week test period from one dataset and one model family. Results could differ in another period, market or model.
- The intervals reflect which stores were sampled, not the choice of test period.
- The validation weeks contain no December, so tuning could not see holiday-season behavior.
- Only a small grid of online settings was tried. A different online learner could behave differently.
- Retraining every 4 weeks was planned as a sensitivity check but has not been run.
- Stores with incomplete or closure-affected histories were removed, so results describe stores with stable weekly series.

## Repository structure

- `notebooks/01_rossmann_weekly_table.ipynb`: downloads the data, checks and cleans it, builds the weekly table and saves it to Google Drive.
- `notebooks/02_forecasting_setups.ipynb`: runs the setups above and produces all results shown here.

## How to run

Both notebooks are written for Google Colab (the free tier is enough). Run `01` first, then `02`. `02` reads the table that `01` saves to Google Drive, so change the Drive path in its first code cell to a folder in your own Drive. All random seeds are fixed.

## Status

The three-way comparison is complete. Possible next steps: a retraining-frequency sensitivity check and other online learners.
