
# Hybrid Complaint Routing - System Card

## Intended Use

Route customer complaints to eight operational
desks while reducing external LLM API usage.

## Architecture

Primary Router:
TF-IDF and Logistic Regression with balanced
class weights.

Secondary Router:
Groq GPT-OSS 120B.

Decision Policy:
Use ML prediction when estimated confidence
is at least 70%.
Otherwise, use the LLM prediction.

## Evaluation

- Evaluation complaints: 40
- Hybrid accuracy: 77.50%
- Hybrid Macro-F1: 76.53%
- Projected LLM calls: 18
- Projected calls avoided: 22
- Projected call reduction: 55.00%

## Limitations

- Small balanced evaluation dataset.
- Confidence estimates may not be calibrated.
- Experimental threshold requires validation.
- LLM may not correct uncertain ML predictions.
- LLM fallback introduces prompt injection risks.
- Provider availability and latency constraints.

## Out-of-Scope

Credit approval, fraud adjudication,
credit scoring and autonomous complaint resolution.

## Monitoring

Monitor confidence distribution, fallback rate,
per-desk performance, API cost, latency,
invalid outputs and security events.

## Deployment Status

Prototype evaluated using previously saved LLM
responses. Further independent evaluation and
operational controls are required before deployment.
