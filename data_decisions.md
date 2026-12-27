# Data decisions: fields, time split and costs

Status: DRAFT, for agreement by all three team members.

## 1. Field policy

Rule: a model may only use information known when the transaction is requested.

| Field | Model input? | Reason |
|---|---|---|
| `type` | Yes | Known at request time |
| `amount` | Yes | Known at request time |
| `step` | No | Used only to split by time and to calculate history |
| `oldbalanceOrg`, `oldbalanceDest` | No | The dataset notes warn against all four balance columns, because detected frauds are cancelled |
| `newbalanceOrig`, `newbalanceDest` | No | Same warning, and only known after the transaction |
| `nameOrig`, `nameDest` | No | Account IDs, which a model could memorise |
| `isFlaggedFraud` | No | Output of an existing rule |
| `isFraud` | No | The label we are predicting |

Anything calculated from an excluded balance or label field is also excluded.

**Leakage experiment:** train one extra model that includes the balance columns
and compare it with the main model. It is for the report only, never for the app.

**Optional extra features:** `type` and `amount` give the model little to learn
from. History features may be added if they use only earlier steps, for example
the number of earlier transactions received by the destination account.
Account IDs may be used to calculate these, but not as inputs.

**Rows:** keep all transaction types. Fraud appears only in TRANSFER and CASH_OUT,
but the review capacity is defined per 10,000 of all transactions.

## 2. Time split

| Period | Steps | Transactions | Frauds | Fraud rate |
|---|---|---:|---:|---:|
| Training | 1-445 | 6,010,937 | 5,007 | 0.083% |
| Calibration | 446-594 | 228,103 | 1,552 | 0.680% |
| Test | 595-743 | 123,580 | 1,654 | 1.338% |

**Why this split:** all three periods contain over 1,500 frauds, and calibration
comes after the drop in transactions at about step 400, as the test period does.
The alternative (1-281, 282-355, 356-743) calibrates on a 0.060% fraud rate and
then tests on 0.340%, a larger relative change.

**Limitations**
- The test fraud rate is about 16 times the training rate, so predicted
  probabilities may be too low. Check calibration carefully.
- A random ranking would score a PR-AUC of about 0.013 on this test period.
  Compare models with that figure, not with 0.5.
- Do not use the test period to choose models, features or thresholds.

## 3. Review capacity

| Reviews per 10,000 | Reviews in test period | Highest possible recall |
|---:|---:|---:|
| 10 | 124 | 7.5% |
| 50 | 618 | 37.4% |
| 100 | 1,236 | 74.7% |
| 200 | 2,472 | 100% |

There are 1,654 frauds in the test period, so even a perfect model cannot catch
them all at the lower capacities. Report recall next to this maximum. The 200
level is our addition, so that full recall is possible.

## 4. Cost assumptions

`cost = reviews x review cost + false positives x false alert cost + missed fraud x missed fraud cost`

| Item | Main value | Lower test | Higher test |
|---|---:|---:|---:|
| One review | 5 | 2 | 10 |
| One false alert (excluding review time) | 10 | 5 | 20 |
| One missed fraud | 500 | 100 | 2,000 |

These are invented cost units, not real money and not PaySim's currency. Change
one value at a time and record whether the preferred model or capacity changes.

## 5. Open questions

- [ ] Do we all agree to the field policy, split and costs?
- [ ] Does the course require a neural network?
- [ ] What are the 16 zero-amount transactions?
- [x] Licence: CC BY-SA 4.0, checked 2026-12-27
