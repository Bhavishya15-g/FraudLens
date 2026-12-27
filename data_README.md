# Data: PaySim

**Source:** https://www.kaggle.com/datasets/ealaxi/paysim1
**What it is:** synthetic mobile-money transactions with fraud labels. No real people or accounts.
**Licence:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), as shown on the Kaggle page (checked 2026-12-27).

## Licence and credit

Under CC BY-SA 4.0 we may use, share and adapt the data if we:

- credit the authors and link to the licence
- say what we changed
- share any adapted version of the data under the same licence

**Credit:** E. A. Lopez-Rojas, A. Elmir and S. Axelsson, "PaySim: A financial
mobile money simulator for fraud detection", 28th European Modeling and
Simulation Symposium (EMSS), 2016. Dataset published on Kaggle by `ealaxi`.

**Our changes:** none to the original file. We split it by time and leave some
columns out of the models. We do not redistribute the data.

## How to get it

1. Sign in to Kaggle and download the dataset.
2. Unzip it and save the CSV as `data/raw/paysim.csv`.
3. Never commit the CSV to GitHub.

## Audit results

Produced by `explore_data.py` on 2026-12-27.

| Check | Result |
|---|---|
| Rows | 6,362,620 |
| Missing values | 0 |
| Duplicate rows | 0 |
| Zero or negative amounts | 16 (kept, to be inspected) |
| Step range (1 step = 1 hour) | 1 to 743 |
| Frauds | 8,213 |
| Fraud rate | 0.1291% (about 1 in 775) |
| Flagged by the existing rule (`isFlaggedFraud`) | 16 |

### Fraud by transaction type

| Type | Transactions | Frauds | Fraud rate |
|---|---:|---:|---:|
| CASH_OUT | 2,237,500 | 4,116 | 0.184% |
| TRANSFER | 532,909 | 4,097 | 0.769% |
| CASH_IN | 1,399,284 | 0 | 0% |
| PAYMENT | 2,151,495 | 0 | 0% |
| DEBIT | 41,432 | 0 | 0% |

### Fraud over time

| Steps | Transactions | Frauds | Fraud rate |
|---|---:|---:|---:|
| 1-99 | 1,059,510 | 1,184 | 0.112% |
| 100-199 | 1,322,664 | 1,062 | 0.080% |
| 200-299 | 1,660,300 | 1,147 | 0.069% |
| 300-399 | 1,713,646 | 1,068 | 0.062% |
| 400-499 | 299,579 | 1,096 | 0.366% |
| 500-599 | 203,330 | 1,038 | 0.511% |
| 600-699 | 92,164 | 1,122 | 1.217% |
| 700-743 | 11,427 | 496 | 4.341% |

Fraud counts stay near 1,100 per 100 steps, but transactions fall sharply after
step 400. The fraud rate therefore rises because there are fewer normal
transactions, not because there is more fraud.
