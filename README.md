# Network Intrusion Detection (CIC-IDS2017)

Detects attack traffic in network flow data and focuses on the question a SOC cares about:
**how many real attacks do we catch, and how many false alarms does the analyst pay for it?**

## What it does
- Cleans CIC-IDS2017 flow CSVs (drops IPs, ports and timestamps so the model can't memorize the lab setup; removes inf/NaN/duplicates)
- Splits **before** any resampling or scaling, by day (train Mon-Wed, test Thu-Fri) or stratified
- Compares imbalance strategies: none, class weights, undersampling, SMOTE
- Compares models: Logistic Regression, Random Forest, Gradient Boosting
- Picks the alert threshold on **validation** data (target about 1% false positives), then reports on the untouched test set
- Reports precision, recall, F1, PR-AUC, false positive rate, false alerts per 1M flows and **recall per attack type**
- Explains the model: permutation importance and a profile of false positives vs true positives
- Serves results in a Streamlit dashboard with a live threshold slider

## Quick start
```bash
pip install -r requirements.txt
python src/train.py --data synthetic          # smoke test, about 1 minute
streamlit run app/dashboard.py
```

## Run on real data
1. Download the **MachineLearningCVE** CSVs from the CIC-IDS2017 page (University of New Brunswick, Canadian Institute for Cybersecurity) into `data/MachineLearningCVE/`.
2. Run:
```bash
python src/train.py --data data/MachineLearningCVE --split stratified
```
Use `--split time` for a day-based split. On real data some attack types (for example PortScan on Friday) never appear in Monday-Wednesday, so a time split shows how the model handles unseen attacks, while `stratified` is the easier benchmark. Report both.

## Important note on the included results
`reports/` was produced from **synthetic data** to prove the pipeline works. Those numbers say nothing about real traffic.
Re-run on CIC-IDS2017 and replace them before putting any figures on your resume or portfolio.
The synthetic run does show the intended behavior: threshold trade-offs, and low-and-slow attacks (brute force, web attacks) being missed.

## Structure
```
src/data.py        loading and cleaning (real) | src/synth.py synthetic generator
src/train.py       training, comparison, evaluation, explanation
app/dashboard.py   Streamlit dashboard
reports/           tables and figures | models/ saved model | data/ sample flows
```

## Limitations to discuss in your write-up
- Lab-generated data differs from production traffic, and attackers adapt (concept drift)
- Duplicate and mislabeled rows are known issues in CIC-IDS2017; cleaning reduces but does not remove them
- Rare classes (Heartbleed, Infiltration) are grouped as "Other" and are not reliably detectable
- Next steps: cross-dataset test on UNSW-NB15, SHAP explanations, an autoencoder trained on benign traffic for unseen attacks
