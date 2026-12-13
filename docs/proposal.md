# FraudLens Project Proposal

## Problem
Investigators need a way to triage simulated transaction alerts, inspect evidence,
and record review decisions. The system does not make accusations or take financial action.

## Intended users
- Investigator: reviews assigned simulated cases.
- Supervisor: changes review capacity and inspects simulated escalations.
- Administrator: imports the dataset and manages the local demo.

## Dataset and access
- Dataset name and Kaggle source
- License/access terms shown on the dataset page
- Raw CSV stays local and is not committed to GitHub

## Prediction-time feature policy
- Allowed: transaction type, amount and pre-transaction balances, if the scenario
  assumes they are available at alert time.
- Excluded: isFraud, isFlaggedFraud, post-transaction balances and account IDs.
- Explain the reason for every allowed or excluded field.

## Models
- Rule baseline: a simple documented amount/type rule.
- Model 1: logistic regression.
- Model 2: a CPU-friendly tree-based classifier.

## Evaluation
- Chronological train, calibration/validation and final test periods.
- PR-AUC and precision/recall at three fixed review capacities.
- Cost estimates for false alerts, missed fraud and investigation time.
- Calibration check if the app displays probabilities.
- Manual review of at least 20 difficult cases.

## Five user journeys
1. Import a valid file and recover after an invalid-file error.
2. Search the queue, open a case and compare scores and explanations.
3. Assign a case and save an investigator decision.
4. Change review capacity and inspect resulting evaluation metrics.
5. Review a simulated escalation and verify the audit history.

## Success criteria
- All five journeys pass after integration.
- Prohibited columns cannot enter model features.
- Review status/history remains after app restart.
- Model comparison and costs can be reproduced from documented commands.

## Architecture
Add a diagram or link to docs/architecture.md.

## Milestones
- v0.1: data pipeline, leakage audit and baseline.
- v0.2: integrated end-to-end app.
- v1.0: tested app, evaluation and final evidence.

## Team responsibilities
Write each member's name and owned files here.

## Risks and limitations
- Dataset is synthetic.
- The model may not perform well outside this dataset.
- Review capacity and costs are assumptions.
- Scores are simulated risk estimates, not findings of fraud.