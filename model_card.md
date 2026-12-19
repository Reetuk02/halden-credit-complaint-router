
# Model Card - Halden Credit

## Model Overview

Model: TF-IDF and Logistic Regression
Version: Balanced Class Weights
Framework: Scikit-learn

## Intended Use

Automatically classify free-text customer
complaints into eight operational desks.

The model is intended to support complaint
routing and reduce manual rerouting workload.

## Training Data

Source: Public CFPB complaint narratives.

- Original dataset: 20,000 complaints
- Training dataset: 16,000 complaints
- Held-out test dataset: 4,000 complaints
- Later-period evaluation: 2,000 complaints

The data includes class imbalance,
masked information and repeated templates.

## Model Configuration

- Vectorizer: TF-IDF
- N-gram range: (1,1)
- Minimum document frequency: 2
- Algorithm: Logistic Regression
- Class weights: Balanced
- Regularization C: 1.0
- Maximum iterations: 1000
- Random seed: 42

## Evaluation Results

| Dataset | Accuracy | Macro-F1 |
|---|---:|---:|
| Historical held-out | 82.33% | 72.11% |
| Later-period drift | 83.20% | 75.55% |

## Drift Analysis

The original model's accuracy declined from
85.80% to 82.40% on later-period complaints.

Balanced class weights improved later-period
accuracy to 83.20% and Macro-F1 from
67.20% to 75.55%.

Recall improved across seven of eight desks.

## Known Failure Modes

- Overlapping financial product terminology.
- Ambiguous complaint narratives.
- Repeated complaint templates.
- Masked or insufficient information.
- Class distribution changes.
- Low recall for some minority desks.

Other lending recall improved to 45.83%
but remains a significant limitation.

Credit reporting recall declined from
97.57% to 85.81% after class balancing
on the later-period dataset.

## Out-of-Scope Uses

The model must not be used for:

- Creditworthiness assessment
- Lending approval
- Fraud adjudication
- Automated legal decisions
- Autonomous complaint resolution

## Monitoring Strategy

Monitor the following:

- Accuracy and Macro-F1
- Per-desk precision and recall
- Complaint category distribution
- Narrative length changes
- Manual rerouting volume
- Prediction confidence
- Human review and override rates

## Deployment Recommendation

Recommend further independent validation
and a controlled production pilot.

The balanced model is a promising candidate
because of improved macro-F1 and minority
desk recall on later-period data.

Production deployment requires business
acceptance criteria, human review,
monitoring and rollback procedures.

## Governance

Track experiment parameters, metrics,
model limitations and artifacts using MLflow.
