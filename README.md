# IBM AI Engineering Professional Certificate – Study Notes

## Progress

- [ ] Module 1: Introduction to Machine Learning
- [ ] Module 2: Linear Regression
- [ ] Module 3: Logistic Regression
- [ ] Module 4: Polynomial & Non-linear Regression
- [ ] Module 5: Model Evaluation & Metrics
- [ ] Module 6: Deep Learning with PyTorch/TensorFlow
- [ ] Module 7: RAG, LangChain & Vector DBs
- [ ] Module 8: Capstone Project

## Key Libraries
- Pandas, NumPy – Data handling
- Scikit-learn – Classical ML
- PyTorch, TensorFlow – Deep learning
- LangChain, FAISS – RAG

## Commands to Remember
```bash
# Train/test split
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Linear regression
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_test)

# Logistic regression
from sklearn.linear_model import LogisticRegression
model = LogisticRegression()
model.fit(X_train, y_train)
probabilities = model.predict_proba(X_test)
```

## Related Repos
- [AgNetworking](https://github.com/Anureyki/AgNetworking) – Your AgTech AI project
- [Sys_Admin.projects](https://github.com/Anureyki/Sys_Admin.projects) – Infrastructure foundation
