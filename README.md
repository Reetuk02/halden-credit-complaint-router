# Halden Credit - Intelligent Complaint Routing

## Business Problem
Automate customer complaint classification across eight desks
and reduce manual rerouting workload.

## Solution Architecture
- Classical ML: TF-IDF and Logistic Regression
- LLM: GPT-OSS 120B through Groq
- Hybrid: Confidence-based ML and LLM routing

## Technology Stack
Python, Pandas, Scikit-learn, Matplotlib, MLflow,
Groq API and Google Colab.

## Project Components
- Data audit and stratified splitting
- Classical ML and LLM evaluation
- Hyperparameter tuning
- Error analysis and data leakage investigation
- Drift monitoring and mitigation
- Hybrid routing
- Model governance

## How to Run
1. Open the project notebook in Google Colab.
2. Obtain the original halden_data_pack.zip.
3. Upload the dataset and extract it.
4. Configure GROQ_API_KEY in Colab Secrets.
5. Execute data preparation and ML training.
6. Generate eval-40 using the assigned learner ID.
7. Use saved LLM responses to reproduce evaluation metrics.
8. Review MLflow experiments and model cards.

## Limitations
Small evaluation dataset, class imbalance, ambiguous
complaints and external API dependency.

Further security and production validation are required.
