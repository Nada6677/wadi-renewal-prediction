# Wadi Fitness Clubs | Membership Non-Renewal Prediction

AE-201 capstone project for SDAIA Academy. The model estimates the probability that an expiring gym membership will lapse (`lapsed = 1`). The predictions help prioritize retention calls before the next expiry month.

## Data and validation

- **Data source:** [SDAIA Academy AE-201 capstone dataset](https://github.com/SDAIAAcademy/ae-201/blob/main/labs/capstone/gym_renewals.csv). The notebook downloads it on the first run.
- **Unit of analysis:** One membership expiry. The dataset contains 12,000 expiries across 18 months.
- **Development:** January 2025 through February 2026 (9,467 rows). Model evaluation uses four expanding chronological folds with a one-month gap.
- **Final test:** March through June 2026 (2,533 rows), held out until the model, features, and contact threshold are selected.
- **Feature selection:** Nine inputs cover membership, payment, and recent activity. IDs and split dates stay outside the model. Age is excluded for data minimization. Exit survey score and member lapse rate are excluded after a leakage audit.

## Modeling and evaluation

The notebook compares a no-contact baseline, a rule that targets members with five or fewer visits in the last 30 days, logistic regression, and histogram gradient boosting. A second boosting model adds the decline in visits between the previous and most recent 30-day windows.

Evaluation covers average precision, ROC AUC, probability calibration, and contact-policy performance by membership plan. A paired bootstrap groups validation observations by member. A challenger qualifies if its adjusted lower confidence bound exceeds an improvement of SAR 2 per expiry over logistic regression.

## Retention contact policy

Each call costs SAR 25. The policy assumes SAR 600 in lost value for a lapse and a 25% success rate for calls to members who would otherwise lapse. Each month, the policy ranks eligible expiries by predicted risk and contacts up to 20% of them, subject to the threshold selected on validation data. Savings are estimates under these assumptions.

## Final test results

The selected logistic regression policy used a contact threshold of 0.3182.

| Metric | Result |
| --- | ---: |
| Average precision | 0.5488 |
| ROC AUC | 0.7559 |
| Contact coverage | 19.94% (505 of 2,533 expiries) |
| Contact precision | 57.62% |
| Recall | 38.54% |
| Expected savings per expiry | SAR 12.25 |
| Total expected savings versus no contact | SAR 31,025 |

## Run in Google Colab

1. Open the project notebook from this repository in Google Colab.
2. Select **Runtime → Run all**.
3. Read the final test metrics in the notebook output or in `results/final.json`.

The notebook uses pandas, NumPy, Matplotlib, and scikit-learn. It writes fold metrics, threshold and calibration plots, bootstrap comparisons, and final test results to `results/`. Plan-level results are in `results/test_slices.csv`.

## Acknowledgements

SDAIA Academy provided the dataset and project brief for the Wadi Fitness Clubs capstone (Option A) in the AE-201 AI Engineering track. Thank you to the course trainer for their guidance throughout the program.

- [SDAIA Academy](https://github.com/SDAIAAcademy)
- [AE-201 course resources](https://github.com/SDAIAAcademy/ae-201)
