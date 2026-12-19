
# Halden Credit — Complaint Routing Case Study

## Situation

Halden Credit requires automated routing of unstructured
customer complaints to eight operational desks. Incorrect
routing increases rework, delays and operational risk.
The project evaluated classical ML, LLM and hybrid approaches
using public CFPB complaint data.

## What I built

I developed a TF-IDF logistic regression classifier and an
LLM-based router using Groq's openai/gpt-oss-120b model.
I tracked experiments using MLflow, evaluated class imbalance,
grouped data splitting, temporal performance degradation,
structured customer replies and prompt injection attacks.
I also tested a confidence-based hybrid router.

## Results

On the same 40 complaints, original classical ML achieved
77.5% accuracy and 78.73% macro F1, while the LLM achieved
75% accuracy and 73.17% macro F1.

Balanced ML achieved 87.5% accuracy and 87.65% macro F1.
The hybrid achieved 77.5% accuracy and 76.53% macro F1,
requiring an estimated 18 LLM calls instead of 40.

On later-period data, class weighting improved macro F1
from 67.20% to 75.55%.

Prompt refinement corrected one observed routing error.
All 40 customer replies passed JSON structure validation.

Guardrails reduced attack success from 50% to 16.67%,
with zero false positives among 40 clean complaints.

## What I would deploy

I recommend a controlled pilot of balanced logistic
regression because it delivered the strongest observed
routing performance without requiring external LLM calls
for classification. Low-confidence cases should be reviewed
by humans. LLM-based acknowledgement generation may be
introduced separately with validation and appropriate controls.

## Risks

The 40-complaint comparison and six-attack security test
are small samples. Other lending remains challenging.
Regex guardrails can be bypassed, and valid JSON does not
guarantee factual or appropriate response content.
The hybrid confidence threshold requires further validation.

## What I would monitor

Monitor per-desk recall, macro F1, misroutes per 1,000,
class distribution, complaint length, confidence distribution,
human review workload, latency, API usage and security
incidents. Investigate sustained performance degradation
before retraining or changing deployment policy.
