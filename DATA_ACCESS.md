# Data access

The Fall 2026 Machine Learning in Finance Credit Risk Challenge used a private split of Credit Fusion’s 2011 *Give Me Some Credit* dataset. The observations and identifiers differ from the original competition files. Only the class split reproduces the results in this report.

Participants with authorized access can follow the private competition link in Brightspace, accept the competition rules, and download the files from the Data tab. Extract the following files into the local `data/` directory without changing their row order.

| File | Rows | Contents |
| --- | ---: | --- |
| `train.csv` | 100,000 | Borrower ID, ten predictors and the binary outcome |
| `test.csv` | 50,000 | Borrower ID and the same predictors |
| `sample_submission.csv` | 50,000 | Test IDs in order and a placeholder probability column |

The report reads these files from the project root. It uses the row order to recreate the five seeded folds. The test labels are withheld. Do not look them up in the original competition data.

The saved notebook contains aggregate results for readers without data access. The repository excludes source records, borrower-level scores and competition files.
