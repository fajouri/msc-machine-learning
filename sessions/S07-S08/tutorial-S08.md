# S08 — Tuning and feature importance (100 XP)
Run S07 setup first; retain its untouched test set.
## 1. Grid search (30 XP)
```python
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV
from sklearn.ensemble import RandomForestClassifier
from sklearn.inspection import permutation_importance
from sklearn.metrics import balanced_accuracy_score
import pandas as pd
rf=RandomForestClassifier(random_state=42)
grid={'n_estimators':[50,100],'max_depth':[3,6,None],'min_samples_leaf':[1,3]}
g=GridSearchCV(rf,grid,cv=cv,scoring='balanced_accuracy',n_jobs=2)
g.fit(Xtr,ytr)
print(g.best_params_,g.best_score_)
```
Calculate candidate count and CV fits (12 and 60, excluding refit).
## 2. Random search (25 XP)
```python
r=RandomizedSearchCV(rf,grid,n_iter=6,cv=cv,scoring='balanced_accuracy',random_state=42,n_jobs=2)
r.fit(Xtr,ytr)
print(r.best_params_,r.best_score_)
best=max([g,r],key=lambda s:s.best_score_).best_estimator_
```
Compare compute budget and CV scores.
## 3. Final evaluation (20 XP)
```python
print(balanced_accuracy_score(yte,best.predict(Xte)))
```
Do not retune after seeing this result.
## 4. Interpret (25 XP)
```python
p=permutation_importance(best,Xte,yte,n_repeats=10,random_state=42,scoring='balanced_accuracy')
names=load_breast_cancer().feature_names
print(pd.Series(p.importances_mean,index=names).sort_values(ascending=False).head())
```
Compare with impurity-based importance; explain correlated features and why importance is not causality. Use holdout interpretation only for reporting, not feature selection. Submit code, comparison and reflections.