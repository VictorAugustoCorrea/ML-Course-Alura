# Introduction to Supervised Machine Learning: Workflows and Decision Boundaries

This project serves as a conceptual and practical **Introduction to Supervised Machine Learning** using the `scikit-learn` library. It covers the transition from basic linear classifiers to non-linear models and interpretable decision trees.

---

## 🔬 Project Workflow & Key Highlights

### 1. **Basic Linear Classification (Animal Modeling)**
* **Core Concept:** Mapping simple binary features to predict mutually exclusive classes.
* **Algorithm:** Linear Support Vector Classifier (`LinearSVC`).
* **Highlight:** Demonstrates how unseen test instances impact the model's **accuracy rate**.

### 2. **User Conversion Prediction (Web Tracking)**
* **Core Concept:** Modeling purchase propensity based on user navigation and behavior.
* **Methodology:** Implements stratified sampling (`train_test_split` with `stratify=y`) to keep class representations consistent across training and test sets.
* **Highlight:** Achieved a high generalization **accuracy of 96.00%**.

### 3. **Feature Scaling and Non-Linear Frontiers (Web Projects)**
* **Core Concept:** Analyzing the critical impact of feature scale disparities on distance-based learning algorithms.
* **Optimization:** Applies standard normalization ($Z = \frac{x - \mu}{\sigma}$) using `StandardScaler` to train an RBF-kernel Support Vector Classifier (`SVC`).
* **Highlight:** Visualizes the **Decision Boundary** in a 2D space to show how the model maps project completion limits.

### 4. **Interpretable Tree-Based Models (Car Sales)**
* **Core Concept:** Understanding the trade-offs between predictive performance and model interpretability (black-box vs. white-box models).
* **Algorithm:** A depth-bounded Decision Tree (`DecisionTreeClassifier` with `max_depth=3`) to prevent *overfitting* and maintain transparency.
* **Highlight:** Provides a complete hierarchical diagram of the decision flow, splitting thresholds, and Gini impurity calculations.

---

## 🛠️ Technological Specifications
* **Language:** Python 3.10+
* **Data Manipulation:** `Pandas` & `NumPy`
* **ML Library:** `scikit-learn`
* **Visualization Suite:** `Matplotlib`, `SeCoborn` & `Graphviz`
