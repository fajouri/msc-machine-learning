# S07 — Cross-validation and leakage (100 XP)
## 1. Split (20 XP)
```python
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split, StratifiedKFold, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
X,y=load_breast_cancer(return_X_y=True)
Xtr,Xte,ytr,yte=train_test_split(X,y,test_size=.2,stratify=y,random_state=42)
cv=StratifiedKFold(5,shuffle=True,random_state=42)
```
Draw the five folds and explain the untouched test set.
## 2. Leakage experiment (30 XP)
```python
bad=StandardScaler().fit_transform(Xtr)
print(cross_val_score(SVC(),bad,ytr,cv=cv))
pipe=make_pipeline(StandardScaler(),SVC())
scores=cross_val_score(pipe,Xtr,ytr,cv=cv)
print(scores,scores.mean(),scores.std())
```
Explain why the first approach leaks validation statistics even if scores are similar.
## 3. Diagnose scenarios (30 XP)
Identify leakage in target-derived features, duplicated patients across folds and future data in time series. Propose dropping unavailable features, group-aware splits and chronological splits respectively.
## 4. Reflection (20 XP)
Compare 3-fold and 5-fold CV using training data only. Report mean and standard deviation and justify a choice. Preserve the holdout for S08.