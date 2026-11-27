# Capstone-liquidity-stress
End-to-end machine learning project predicting whether a mobile money customer will face liquidity stress in the next 30 days, using six months of transaction behaviour. Includes EDA, feature engineering, model comparison and findings.
Goal: Build an end-to-end machine learning solution that predicts whether a mobile money customer will face liquidity stress in the next 30 days, using six months of transaction behaviour. We will explore the data, clean and engineer features, compare models, and report our findings and recommendations.
Role	People	Owns
me: lead and integrator	1 person	Plan, daily check-ins, merging the notebook, final submission, "approach and decisions" write-up
EDA and visualisation	1–2 people	Target imbalance, distributions, stress rate by region, segment, earning pattern and age, balance and activity patterns
Cleaning, preprocessing and validation	1 person	Dtypes, duplicates, outliers and skew (transaction values are heavy-tailed), encoding, the preprocessing pipeline, and the customer-grouping check above
Feature engineering	2 people	Trends across M1 to M6 (recent vs oldest), averages and volatility, inflow vs outflow ratios, balance trend, count of inactive months, customer-level aggregates
Modelling	2 people	Baseline, then tree-based models, tuning, and imbalance handling; split the model families between them
Evaluation, interpretation and report	1 person	Metrics, PR and ROC curves, threshold choice, SHAP or feature importance, findings and recommendations
10-day timeline (Fri 27 Nov to Sun 6 Dec)
Day	Date	Goal	Output
	Fri 27 Nov	Read the brief together, assign roles, ask the lecturer the three questions above, set up repo and notebook skeleton	Roles list, notebook skeleton
	Sat 28 Nov	First-look checks, start EDA and cleaning, confirm the customer structure	Data-quality notes, first plots
	Sun 29 Nov	Finish EDA, build the preprocessing pipeline	Cleaned data, list of EDA insights
	Mon 30 Nov	Feature engineering and validation scheme (stratified vs grouped folds, both tested)	Feature set v1, documented CV setup
	Tue 1 Dec	Baselines: logistic regression and a simple tree	A baseline score to beat
	Wed 2 Dec	Stronger models: random forest, XGBoost, LightGBM, one family per modeller	Comparison table v1
	Thu 3 Dec	Tuning, class weights or resampling, threshold selection	Tuned models
	Fri 4 Dec	Pick the final model, full evaluation, SHAP, test predictions	Final metrics, predictions file
	Sat 5 Dec	Write findings, conclusions and recommendations, and tidy the notebook so it runs top to bottom	Complete draft
 Sun 6 Dec	Rerun from scratch, review, submit (keep as a buffer)	Submitted project
