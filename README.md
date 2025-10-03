# Supervised Learning Final Project: Predicting Speed-Dating Matches

This project applies supervised learning methods to predict outcomes in a speed-dating event, using the Columbia Business School Speed Dating Experiment dataset (2002–2004).  

## Project Overview
- **Goal**: Predict whether both individuals in a pair wanted to see each other again (target = `match`).  
- **Dataset**: 8,378 rows × 195 features, collected during real speed-dating events.  
- **Challenge**: Imbalanced classification problem (~16.5% positive matches).  

## Methods
- Baseline: Dummy Classifier  
- Logistic Regression (tuned, `C=0.1`)  
- Random Forest (tuned, `max_depth=14`, `min_samples_leaf=5`)  

## Results
| Model                | ACC   | F1    | ROC AUC | PR AUC |
|-----------------------|-------|-------|---------|--------|
| Dummy                 | 0.835 | 0.000 | 0.500   | 0.165  |
| Logistic Regression   | 0.807 | 0.574 | 0.873   | 0.581  |
| Random Forest         | 0.850 | 0.569 | 0.868   | 0.580  |

- Relational features (liking, attractiveness, fun, shared interests) were most predictive.  
- Demographics (career, age, hometown) had little effect.  

## Discussion
- Logistic Regression offered the best balance of interpretability and predictive power.  
- Random Forest captured nonlinear patterns but had weaker recall.  
- Both models highlighted that short-term impressions were key predictors of mutual interest.  

## Limitations and Next Steps
- Imbalanced dataset limited recall for matches.  
- Future work could test XGBoost, SMOTE balancing, and feature engineering.  

## Files
- `Final Project Supervised Learning.ipynb` – Notebook with code and analysis  
- `Final Project Supervised Learning.pdf` – Report-style export  


