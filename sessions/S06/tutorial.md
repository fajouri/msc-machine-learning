# S06 — Guided lab (100 XP)
Open a new Colab notebook. Run each block in order.
## 1. Prepare data (20 XP)
```python
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.svm import SVC
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import classification_report
X,y=load_breast_cancer(return_X_y=True)
Xtr,Xte,ytr,yte=train_test_split(X,y,test_size=.2,stratify=y,random_state=42)
print(Xtr.shape,Xte.shape)
```
Explain stratification and record dimensions.
## 2. Compare models (30 XP)
```python
models={'tree':DecisionTreeClassifier(random_state=42),'forest':RandomForestClassifier(n_estimators=100,random_state=42),'svm':make_pipeline(StandardScaler(),SVC()),'boost':GradientBoostingClassifier(random_state=42)}
scores={n:cross_val_score(m,Xtr,ytr,cv=5,scoring='balanced_accuracy').mean() for n,m in models.items()}
print(scores)
```
Rank models and explain bagging versus boosting.
## 3. Investigate complexity (30 XP)
Repeat training-only CV for forest max_depth values 2, 5 and None; compare results. Repeat SVM with C=.1,1,10. Explain why scaling belongs inside the pipeline. Do not inspect test results.
## 4. Final evaluation (20 XP)
```python
winner=models[max(scores,key=scores.get)]
winner.fit(Xtr,ytr)
print(classification_report(yte,winner.predict(Xte)))
```
Report limitations and explain why test data must not guide choices. Submit code, scores and reflections. XP is awarded for evidence and reasoning, not highest accuracy.