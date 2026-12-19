# SCSE3040 — Machine Learning Operations
# MODULE 1: COMPLETE REVISION NOTES
### Lectures 1–6 | Bennett University | B.Tech CSE

---

# LECTURE 1 — MEET THE PROJECT: ONE MODEL, TWENTY-EIGHT LECTURES

## 1. What is the Project?

We are building a **Food Delivery Time Prediction System**.

Its purpose is to predict how much time a food delivery will take.

**Input features:**
- `distance_km` — distance between restaurant and customer.
- `prep_time_min` — food preparation time.
- `traffic_level` — traffic level (1–3).
- `rain` — whether it is raining (0 or 1).

**Output / Target:**
- `delivery_min` — predicted delivery time in minutes.

Example: If the inputs indicate high traffic and long distance, the model may predict 45 minutes.

## 2. What is MLOps?

MLOps stands for **Machine Learning Operations**.

It combines Machine Learning, software engineering and operations practices to build, deploy, manage and monitor ML models reliably in production.

**Remember:** A model working in a notebook is not necessarily a production-ready application.

## 3. Eight Tools in the ML Project

| Tool | Purpose |
|---|---|
| Jupyter Notebook | Experiment and train models |
| Package / Virtual Environment | Manage dependencies |
| MLflow | Track experiments and models |
| FastAPI | Expose model through an API |
| Docker | Package application with dependencies |
| Kubernetes | Manage and scale containers |
| CI/CD | Automate testing and deployment |
| Monitoring | Track model and application performance |

**Flow:**

Notebook → Package → MLflow → FastAPI → Docker → Kubernetes → CI/CD → Monitoring

## 4. Important Development Concepts

**Google Colab:** Cloud-based environment used to run Python notebooks without depending on local hardware.

**Local Environment:** Running the project on our own computer.

**Virtual Environment:** An isolated Python environment that maintains project-specific dependencies and avoids package conflicts.

**Git Clone:** Downloads an existing Git repository to the local computer.

**requirements.txt:** Contains the Python packages and their dependencies required by a project.

**.gitignore:** Specifies files and folders that Git should ignore, such as virtual environments, datasets and secret files.

Important commands:

```bash
git clone <repository-url>
python -m venv .venv
pip install -r requirements.txt
```

Activate on Windows:

```bash
.venv\Scripts\activate
```

---

# LECTURE 2 — WHY MLOPS? FROM NOTEBOOK TO REAL USERS

## 1. Why do we need MLOps?

A Machine Learning model may work perfectly in a notebook but fail after deployment because of:
- Different environments.
- Changing data.
- Model performance degradation.
- Dependency issues.
- Deployment failures.

MLOps makes ML systems reliable and manageable in production.

## 2. Three Promises of MLOps

| Promise | Meaning |
|---|---|
| Repeatable | Same code, data and environment should reproduce the result |
| Reachable | Model should be available to real users through an application/API |
| Watched | Model performance and data should be continuously monitored |

## 3. ML Lifecycle

**Collect Data → Build Features → Train → Evaluate → Deploy → Monitor → Collect Data**

Explanation:

1. Collect Data: Gather raw data.
2. Build Features: Convert raw data into useful model inputs.
3. Train: Train the ML model.
4. Evaluate: Measure model performance.
5. Deploy: Make the model available to users.
6. Monitor: Check model performance and detect problems.
7. Collect Data: Use new data to improve or retrain the model.

It is a continuous cycle, not a one-time process.

## 4. DevOps vs MLOps

| DevOps | MLOps |
|---|---|
| Focuses on software development and operations | Focuses on ML development and operations |
| Versions source code | Versions code, data and models |
| Tests software functionality | Tests software and model quality |
| Monitors application performance | Monitors application and model performance |
| Handles software deployment | Handles model deployment and retraining |

## 5. Data Drift

Data Drift occurs when the statistical distribution of incoming production data changes compared to the training data.

Example: A food delivery model was trained mostly on normal traffic data, but now receives much more heavy-traffic data.

This change can reduce prediction accuracy.

## 6. Model Degradation

Model degradation means a model's predictive performance decreases over time.

**Important difference:**
- Data Drift: Input data distribution changes.
- Model Degradation: Model performance becomes worse.

Drift can contribute to degradation, but they are not identical.

## 7. Why Monitoring is Important?

- Detects changing data.
- Identifies declining model performance.
- Helps decide when retraining is required.
- Maintains reliability in production.

---

# LECTURE 3 — FIRST PREDICTIONS: TWO QUESTIONS, ONE HONEST SCORE

## 1. Regression vs Classification

| Regression | Classification |
|---|---|
| Predicts numerical values | Predicts categories or labels |
| Output is continuous | Output is a class |
| Example: Delivery time = 35 minutes | Example: Late / On-time |
| Metrics: MAE, RMSE | Metrics: Accuracy, Precision, Recall |

**Exam definition:**

Regression is a supervised learning technique used to predict continuous numerical values, whereas classification predicts discrete class labels.

## 2. Train-Test Split

Dataset is divided into two parts:

- Training Set: Used to train the model.
- Testing Set: Used to evaluate the model on unseen data.

Common split: **80% training and 20% testing.**

Example: For 600 rows:
- Training = 480 rows.
- Testing = 120 rows.

Python:

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

**random_state=42:** Ensures reproducibility by making the split consistent across runs.

## 3. Overfitting

Overfitting occurs when a model learns the training data too closely, including noise, and performs poorly on unseen data.

Example:
- Training error = 0
- Testing error = 3.43

The model memorised training examples instead of learning a general pattern.

**Prevention:**
- Limit model complexity.
- Use train-test validation.
- Apply regularization.
- Use more representative training data.

## 4. Data Leakage

Data leakage occurs when information from testing data or future information improperly influences model training.

It leads to unrealistically good evaluation results.

**Prevention:**
- Split data before fitting preprocessing steps.
- Fit scalers and transformations only on training data.
- Keep test data separate until evaluation.

## 5. Evaluation Metrics

### A. MAE — Mean Absolute Error

MAE measures the average absolute difference between actual and predicted values.

Formula:

MAE = (1/n) × Σ |Actual − Predicted|

Example:

Actual = [10, 20, 30]

Predicted = [12, 18, 33]

Absolute errors = [2, 2, 3]

MAE = (2 + 2 + 3) / 3 = **2.33**

Interpretation: The model's prediction is off by 2.33 units on average.

Lower MAE is better.

### B. RMSE — Root Mean Squared Error

RMSE measures prediction error while penalising large errors more heavily.

Formula:

RMSE = √[(1/n) × Σ(Actual − Predicted)²]

Important:
- RMSE is sensitive to large errors.
- Lower RMSE is better.
- RMSE is always greater than or equal to MAE for the same errors.

### C. Baseline Model

A baseline is a simple reference model against which advanced models are compared.

Example: Always predicting the average delivery time.

A useful ML model should perform better than the baseline.

### D. Classification Metrics

**Accuracy:** Fraction of total predictions that are correct.

Accuracy = Correct Predictions / Total Predictions

**Precision:** Out of all positive predictions, how many were actually positive?

Precision = TP / (TP + FP)

**Recall:** Out of all actual positive cases, how many did the model correctly identify?

Recall = TP / (TP + FN)

Where:
- TP = True Positive
- FP = False Positive
- FN = False Negative

**Important:** Accuracy can be misleading for imbalanced datasets.

---

# LECTURE 4 — A TOOLBOX OF MODELS: MEASURE, DON'T GUESS

## 1. Logistic Regression

- A supervised classification algorithm.
- Predicts the probability of a class.
- Uses a sigmoid function to map output between 0 and 1.
- A threshold (commonly 0.5) converts probability into a class label.

Example: Probability of an order being late = 0.8 → classify as Late.

**Remember:** Despite its name, Logistic Regression is primarily used for classification.

## 2. K-Nearest Neighbors (KNN)

- A supervised learning algorithm.
- Finds the K nearest data points.
- Classification uses majority voting among neighbours.
- Regression uses the average of neighbouring values.
- Stores training data and predicts using distance calculations.

**Important:** KNN is sensitive to feature scaling.

## 3. Support Vector Machine (SVM)

- A supervised learning algorithm.
- Finds a decision boundary that maximizes the margin between classes.
- Support vectors are the data points closest to the decision boundary.
- Kernels can help classify non-linear data.

## 4. Decision Tree

- A tree-based supervised learning algorithm.
- Root node represents the starting decision.
- Internal nodes represent conditions.
- Branches represent outcomes.
- Leaf nodes represent final predictions.

**max_depth:** Controls the maximum depth of the tree and helps prevent overfitting.

## 5. Random Forest

- An ensemble learning algorithm.
- Combines multiple decision trees.
- Classification uses majority voting.
- Regression uses averaging.
- Usually more robust than a single decision tree.

## 6. Supervised vs Unsupervised Learning

| Supervised Learning | Unsupervised Learning |
|---|---|
| Uses labelled data | Uses unlabelled data |
| Learns from input-output examples | Finds hidden patterns |
| Regression and Classification | Clustering |
| Example: Predict delivery time | Example: Group customers |

## 7. K-Means Clustering

K-Means is an unsupervised learning algorithm that divides data into K clusters based on similarity.

**Steps:**

1. Choose the number of clusters K.
2. Initialize K centroids.
3. Assign each data point to the nearest centroid.
4. Recalculate centroids using the mean of assigned points.
5. Repeat until assignments or centroids stabilize.

**Important points:**
- K determines the number of clusters.
- Feature scaling is important because K-Means uses distance.
- It does not require labelled data.
- It does not directly provide classification accuracy without ground-truth labels.

## 8. Model Comparison — Lecture Example

Delivery-time prediction MAE:

| Model | MAE |
|---|---:|
| Always Guess Average (Baseline) | 10.32 |
| Linear Regression | 1.92 |
| Random Forest | 2.43 |
| KNN | 2.91 |
| Decision Tree | 3.22 |
| SVR | 3.70 |

**Conclusion:** Linear Regression performed best on this particular generated dataset because it achieved the lowest MAE.

Remember: Lower MAE = Better prediction performance.

---

# LECTURE 5 — THE SHOPKEEPER'S LEDGER: GIT FOR CODE

## 1. What is Git?

Git is a distributed version control system used to track changes in source code and collaborate with other developers.

It maintains a history of project changes.

## 2. Three Main Areas in Git

**Working Directory → Staging Area → Repository**

1. Working Directory: Where files are created and modified.
2. Staging Area: Contains changes selected for the next commit.
3. Repository: Stores committed snapshots and project history.

## 3. Important Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initializes a Git repository |
| `git status` | Shows file status |
| `git add file` | Adds changes to staging |
| `git commit -m "message"` | Saves a snapshot |
| `git log --oneline` | Shows compact commit history |
| `git clone URL` | Copies a remote repository |
| `git push` | Uploads commits to remote |
| `git pull` | Fetches and integrates remote changes |
| `git branch` | Lists branches |
| `git switch -c feature` | Creates and switches to a branch |
| `git merge branch` | Merges another branch |

## 4. Git vs GitHub

| Git | GitHub |
|---|---|
| Version control tool | Cloud-based code hosting platform |
| Works locally | Hosts remote repositories |
| Tracks changes and commits | Supports collaboration and code review |

**origin:** Common default name for a remote repository.

## 5. Commit

A commit is a saved snapshot of the staged changes in a Git repository.

Good commit messages should clearly explain the change.

Example:

```bash
git add app.py
git commit -m "Add delivery time prediction logic"
```

Avoid vague messages such as `update`, `final`, or `changes`.

## 6. Branching

A branch is an independent line of development.

It allows developers to work on new features without disturbing the main codebase.

```bash
git switch -c feature-login
```

## 7. Pull Request (PR)

A Pull Request is a request to merge changes from one branch into another.

Benefits:
- Code review.
- Collaboration.
- Discussion.
- Finding bugs before merging.

## 8. Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes, usually because conflicting edits were made to the same part of a file.

**Resolution steps:**

1. Open the conflicting file.
2. Identify conflicting sections.
3. Select or combine the correct changes.
4. Remove conflict markers.
5. Stage and commit the resolved file.

Common markers:

```text
<<<<<<< HEAD
Current branch changes
=======
Incoming branch changes
>>>>>>> feature
```

## 9. Git and Jupyter Notebooks

Jupyter Notebook files (`.ipynb`) store:
- Code cells.
- Outputs.
- Charts.
- Execution counts.
- Metadata.

Best practice: Clear unnecessary notebook outputs before committing to keep files clean and reduce repository size.

## 10. .gitignore

`.gitignore` specifies files and folders that Git should ignore.

Example:

```text
.venv/
__pycache__/
.env
data/
```

**Important:** `.gitignore` does not automatically untrack files that are already tracked by Git.

---

# LECTURE 6 — THE CLOAKROOM RECEIPT: VERSIONING DATA WITH DVC

## 1. Why Git Alone Fails for Large Datasets

Git is designed mainly for source code and text changes, not large growing datasets.

Problems:
1. Large datasets increase repository size.
2. Every committed version remains in Git history.
3. Cloning becomes slower.
4. Data diffs are difficult to review.
5. Deleting a file does not remove its previous committed versions.

**Example:** Five versions of a 400 MB dataset can make a repository very large even if the dataset is deleted later.

## 2. What is DVC?

DVC stands for **Data Version Control**.

It manages large datasets separately from Git and helps maintain their versions.

**Cloakroom Analogy:**

- Git = Keeps the receipt.
- DVC cache = Keeps the actual luggage/data.
- `.dvc` file = Small receipt pointing to the exact dataset version.

## 3. Git vs DVC

| Git | DVC |
|---|---|
| Tracks source code | Manages large datasets |
| Stores `.dvc` receipt in Git | Stores actual data in cache/storage |
| Tracks code history | Tracks dataset versions |
| `git checkout` restores Git metadata | `dvc checkout` restores corresponding data |

## 4. Important DVC Commands

### A. Initialize DVC

```bash
dvc init
```

Initializes DVC inside an existing Git repository.

It creates configuration files such as:
- `.dvc/`
- `.dvcignore`

These small text files can be committed to Git.

### B. Track a Dataset

```bash
dvc add data/delivery_times.csv
```

It:
1. Manages the actual dataset in DVC cache.
2. Creates `data/delivery_times.csv.dvc`.
3. Updates `.gitignore` to prevent the raw CSV from being committed directly to Git.

### C. Push and Pull

```bash
dvc push
dvc pull
```

- `dvc push`: Uploads DVC-managed data to configured remote storage.
- `dvc pull`: Downloads data from configured remote storage.

### D. Restore Dataset

```bash
git checkout <commit-id>
dvc checkout
```

- `git checkout`: Restores the old `.dvc` receipt.
- `dvc checkout`: Restores the actual dataset matching that receipt.

## 5. Understanding the .dvc Receipt

Example:

```yaml
outs:
- md5: ccd4653d50a9b58b3d540335c0f31796
  size: 10783
  hash: md5
  path: delivery_times.csv
```

Important fields:

| Field | Meaning |
|---|---|
| md5 | Fingerprint of file contents |
| size | File size in bytes |
| hash | Hash algorithm used |
| path | Dataset file path |

**MD5 Fingerprint:** A fingerprint generated from file contents. Even a small content change normally produces a different fingerprint.

The small receipt represents the exact dataset version that should be restored.

## 6. Creating a New Dataset Version

After modifying the CSV:

```bash
dvc add data/delivery_times.csv

git add data/delivery_times.csv.dvc

git commit -m "Update dataset version"
```

The receipt changes because the dataset fingerprint and possibly its size have changed.

## 7. Switching Between Dataset Versions

Lecture example:

| Git Commit | Fingerprint | Rows |
|---|---|---:|
| `53547ab` | `ccd4653d...` | 600 |
| `6187ffb` | `71a3d897...` | 650 |

To restore 600 rows:

```bash
git checkout 53547ab
dvc checkout
```

To restore 650 rows:

```bash
git checkout 6187ffb
dvc checkout
```

**Most important exam point:** Running only `git checkout` changes the receipt, not necessarily the actual dataset. Both commands are required.

## 8. Common DVC Mistakes

- Running `dvc add` but not committing the receipt.
- Forcing raw CSV files into Git using `git add -f`.
- Deleting `.dvc/cache`, which can remove locally available old data versions.
- Running `dvc init` outside a Git repository.
- Editing a CSV but forgetting to run `dvc add` again.

---

# IMPORTANT DIFFERENCES — QUICK EXAM REVISION

| Comparison | Main Difference |
|---|---|
| Regression vs Classification | Number vs Class |
| Overfitting vs Data Leakage | Memorising training data vs Test information entering training |
| MAE vs RMSE | Absolute error vs Squared-error penalty |
| Supervised vs Unsupervised | Labelled vs Unlabelled data |
| Git vs GitHub | Version control tool vs Hosting platform |
| Git vs DVC | Code/history vs Large dataset management |
| Data Drift vs Model Degradation | Change in input distribution vs Reduction in model performance |
| Decision Tree vs Random Forest | One tree vs Multiple trees |

---

# IMPORTANT FORMULAS

**1. MAE**

MAE = (1/n) × Σ |yᵢ − ŷᵢ|

**2. RMSE**

RMSE = √[(1/n) × Σ(yᵢ − ŷᵢ)²]

**3. Accuracy**

Accuracy = (TP + TN) / (TP + TN + FP + FN)

**4. Precision**

Precision = TP / (TP + FP)

**5. Recall**

Recall = TP / (TP + FN)

**Remember:** Lower MAE and RMSE indicate better regression performance.

---

# EXAM PRIORITY — MODULE 1

## Important 2-Mark Questions

1. Define MLOps.
2. What are the three promises of MLOps?
3. Define Data Drift.
4. Differentiate Regression and Classification.
5. What is Overfitting?
6. Define Data Leakage.
7. What is a baseline model?
8. What is MAE and RMSE?
9. Define Logistic Regression.
10. What is KNN?
11. What is a Support Vector Machine?
12. What is Random Forest?
13. Differentiate Supervised and Unsupervised Learning.
14. What is K-Means?
15. Define Git and GitHub.
16. What is a Git commit?
17. What is a Pull Request?
18. What is a Merge Conflict?
19. What is DVC?
20. What is an MD5 fingerprint?

## Important 6-Mark Questions

1. Explain the ML lifecycle and the role of MLOps.
2. Differentiate DevOps and MLOps.
3. Explain train-test split, overfitting and data leakage.
4. Explain MAE, RMSE and baseline evaluation.
5. Explain Logistic Regression, KNN, SVM and Decision Tree.
6. Explain K-Means clustering with its steps.
7. Explain Git's Working Directory, Staging Area and Repository.
8. Explain branching, Pull Requests and merge conflicts.
9. Explain why Git is unsuitable for large datasets and how DVC solves the problem.
10. Explain how DVC tracks and restores dataset versions.

## Important 8-Mark Questions

1. Explain the complete MLOps lifecycle with a suitable food-delivery prediction example.
2. Explain the difference between regression and classification, train-test split, overfitting, data leakage and evaluation metrics.
3. Explain different ML algorithms and compare their performance using MAE.
4. Explain Git version control, branching, Pull Requests and merge conflict resolution.
5. Explain DVC architecture, `dvc add`, MD5 fingerprint and dataset version restoration using `git checkout` and `dvc checkout`.

---

# LAST-MINUTE MEMORY SHEET

| Topic | One-Line Recall |
|---|---|
| MLOps | Reliable ML in production |
| Repeatable | Reproduce the same result |
| Reachable | Model available to users |
| Watched | Monitor model performance |
| Regression | Predict a number |
| Classification | Predict a class |
| Train-Test Split | Training and unseen testing data |
| Overfitting | Memorises training data |
| Data Leakage | Unfair information enters training |
| MAE | Average absolute error |
| RMSE | Penalises large errors more |
| Logistic Regression | Classification using probability |
| KNN | Nearest neighbours vote/average |
| SVM | Maximum-margin boundary |
| Decision Tree | Tree-based decisions |
| Random Forest | Multiple decision trees |
| K-Means | Unsupervised clustering |
| Git | Tracks code history |
| GitHub | Hosts remote repositories |
| Branch | Separate development line |
| PR | Request to merge changes |
| Merge Conflict | Conflicting changes need manual resolution |
| .gitignore | Excludes selected files from Git |
| DVC | Versions large datasets |
| .dvc receipt | Pointer to dataset version |
| MD5 | Dataset fingerprint |
| dvc add | Track dataset |
| dvc push | Upload dataset to remote |
| dvc pull | Download dataset from remote |
| dvc checkout | Restore dataset version |

**FINAL MODULE 1 TAKEAWAY:**

MLOps makes machine learning systems repeatable, reachable and monitored. We prepare and evaluate models using appropriate ML algorithms and metrics, manage source code using Git, and manage large dataset versions using DVC. This ensures that the same model can be reproduced using the exact code and data versions.
