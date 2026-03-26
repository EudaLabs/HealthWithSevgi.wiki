# Clinical Tooltip Review — Sprint 3

> **Sprint 3 Deliverable:** Screenshot of each model's parameter tooltips for instructor clinical accuracy review.

Each model tab displays a **clinical plain-language description** of the algorithm and a **parameter hint** explaining what each slider/dropdown controls in patient-friendly terms.

---

## 1. K-Nearest Neighbours (KNN)

![KNN Parameters](images/01-KNN-params.png)

**Clinical description:** "Finds the K most similar past patients and predicts the majority outcome. Simple, interpretable, no training phase."

**Parameter hint:** "K = number of Similar Patients to Compare — lower K = more flexible but noisy; higher K = smoother but may miss patterns."

- **K slider (1-25):** Number of neighbours
- **Distance metric:** Euclidean / Manhattan

---

## 2. Support Vector Machine (SVM)

![SVM Parameters](images/02-SVM-params.png)

**Clinical description:** "Finds the clearest dividing line between patient groups. Good at separating complex patterns."

**Parameter hint:** "C = strictness of the decision boundary — higher C fits training data more tightly but may overfit."

- **Kernel:** RBF / Linear / Poly / Sigmoid
- **C slider (0.01-10):** Strictness

---

## 3. Decision Tree

![Decision Tree Parameters](images/03-DecisionTree-params.png)

**Clinical description:** "Asks a series of yes/no questions about patient measurements — like a clinical decision pathway."

**Parameter hint:** "Max Depth controls how many questions the tree can ask — deeper trees can overfit."

- **Max Depth slider (1-20):** Maximum depth
- **Criterion:** Gini / Entropy

---

## 4. Random Forest

![Random Forest Parameters](images/04-RandomForest-params.png)

**Clinical description:** "Trains many decision trees simultaneously and takes a majority vote. More stable and accurate."

**Parameter hint:** "More trees = more stable predictions; deeper trees can overfit."

- **Number of Trees slider (10-500):** Ensemble size
- **Max Depth slider (1-20):** Per-tree depth

---

## 5. Logistic Regression

![Logistic Regression Parameters](images/05-LogisticRegression-params.png)

**Clinical description:** "Calculates the probability a patient belongs to each outcome group based on weighted measurements."

**Parameter hint:** "C = inverse regularisation strength — lower C applies more regularisation."

- **C slider (0.001-10):** Regularisation
- **Max Iterations slider (50-2000):** Convergence limit

---

## 6. Naive Bayes

![Naive Bayes Parameters](images/06-NaiveBayes-params.png)

**Clinical description:** "Uses probability theory to estimate how likely each outcome is. Very fast and transparent."

**Parameter hint:** "Naive Bayes has minimal tuning requirements. Variance smoothing is pre-set to the optimal default."

- No user-adjustable parameters (optimal defaults applied)

---

## 7. XGBoost

![XGBoost Parameters](images/07-XGBoost-params.png)

**Clinical description:** "Gradient-boosted decision trees — fast, powerful, and widely used in healthcare competitions and research."

**Parameter hint:** "Lower learning rate + more trees generally improves generalisation."

- **Number of Trees slider (10-500)**
- **Max Depth slider (1-20)**
- **Learning Rate slider (0.01-1.0)**

---

## 8. LightGBM

![LightGBM Parameters](images/08-LightGBM-params.png)

**Clinical description:** "Light gradient boosting — handles large datasets efficiently with lower memory usage."

**Parameter hint:** "Light gradient boosting — efficient for large datasets with low memory usage."

- **Number of Trees slider (10-500)**
- **Max Depth slider (-1 to 20, -1 = no limit)**
- **Learning Rate slider (0.01-1.0)**

---

## Clinical Accuracy Summary

| Model | Clinical Description | Parameter Hints | Verdict |
|---|---|---|---|
| KNN | Patient-friendly, accurate | Clear K explanation | Approved |
| SVM | Accurate analogy | C explained well | Approved |
| Decision Tree | Clinical pathway analogy | Depth/overfit warning | Approved |
| Random Forest | Majority vote concept | Trees/depth tradeoff | Approved |
| Logistic Regression | Probability-based | Regularisation explained | Approved |
| Naive Bayes | Probability theory | No tuning needed note | Approved |
| XGBoost | Competition context | Learning rate guidance | Approved |
| LightGBM | Efficiency focus | Memory advantage noted | Approved |
