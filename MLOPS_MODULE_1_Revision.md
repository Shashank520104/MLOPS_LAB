# SCSE3040 — Machine Learning Operations
# MODULE 1: FINAL EXAM REVISION
### Lectures 1–6 | Bennett University | B.Tech CSE

---

# LECTURE 1 — INTRODUCTION TO MLOPS

## 1. Food Delivery Time Prediction Project

### What are we building?

Hum ek **Food Delivery Time Prediction System** bana rahe hain.

Iska kaam restaurant se customer tak food pahunchne mein kitna time lagega, predict karna hai.

**Input Features:**

- `distance_km`: Restaurant aur customer ke beech distance.
- `prep_time_min`: Food prepare hone mein lagne wala time.
- `traffic_level`: Traffic level (1–3).
- `rain`: Rain ho rahi hai ya nahi (0 or 1).

**Output / Target:**

- `delivery_min`: Predicted delivery time.

**Example:** Agar distance zyada hai, traffic heavy hai aur rain ho rahi hai, toh model delivery time 45 minutes predict kar sakta hai.

**Exam answer:** A Food Delivery Time Prediction System is a machine learning application that predicts delivery time using features such as distance, preparation time, traffic and weather conditions.

## 2. What is MLOps?

**Full Form:** Machine Learning Operations.

MLOps combines Machine Learning, software engineering and operations practices to build, deploy, manage and monitor ML models reliably in production.

### Easy Explanation

Socho tumne notebook mein ek ML model train kiya. Notebook mein prediction bilkul sahi aa rahi hai.

Lekin ab real users ko model use karwana hai. Model ko API banana padega, dependencies manage karni padengi, deploy karna padega aur check karna padega ki time ke saath performance kharab toh nahi ho rahi.

In sabhi activities ko systematically manage karna hi MLOps hai.

**Remember:** Notebook mein model chal jaana aur real-world production mein reliably chalna dono alag cheezein hain.

**Exam-ready answer:** MLOps is a set of practices that combines machine learning, software engineering and operations to automate and manage the ML lifecycle, ensuring reliable deployment, reproducibility and continuous monitoring of machine learning models.

## 3. Eight Tools Used in the ML Project

| Tool | Purpose |
|---|---|
| Jupyter Notebook | Experiment and train ML models |
| Package / Virtual Environment | Manage project dependencies |
| MLflow | Track experiments, metrics and models |
| FastAPI | Expose the model through an API |
| Docker | Package application and dependencies |
| Kubernetes | Manage and scale containers |
| CI/CD | Automate testing and deployment |
| Monitoring | Track application and model performance |

**Overall flow:**

`Notebook → Package → MLflow → FastAPI → Docker → Kubernetes → CI/CD → Monitoring`

### Understand the flow

1. **Notebook:** Model develop aur train karte hain.
2. **Package:** Required libraries aur dependencies manage karte hain.
3. **MLflow:** Experiments aur model performance track karte hain.
4. **FastAPI:** Model ko API ke through accessible banate hain.
5. **Docker:** Application ko dependencies ke saath package karte hain.
6. **Kubernetes:** Containers ko manage aur scale karta hai.
7. **CI/CD:** Testing aur deployment automate karta hai.
8. **Monitoring:** Check karta hai ki application aur model production mein sahi perform kar rahe hain ya nahi.

## 4. Important Development Concepts

### Google Colab

Google Colab is a cloud-based environment used to run Python notebooks without depending entirely on local hardware.

**Easy:** Apne laptop par heavy setup ki zarurat nahi; cloud resources use karke notebook run kar sakte ho.

### Local Environment

Running the project on our own computer.

### Virtual Environment

A virtual environment is an isolated Python environment that manages project-specific dependencies and prevents package conflicts.

**Example:** Project A ko NumPy ka old version chahiye aur Project B ko new version. Virtual environments dono projects ki dependencies separate rakhte hain.

### Git Clone

Downloads an existing remote Git repository to the local computer.

```bash
git clone <repository-url>
```

### requirements.txt

Contains the Python packages and dependencies required by a project.

```bash
pip install -r requirements.txt
```

### .gitignore

Specifies files and folders that Git should ignore, such as virtual environments, datasets and secret files.

Example:

```text
.venv/
.env
__pycache__/
data/
```

### Virtual Environment Commands

Create:

```bash
python -m venv .venv
```

Activate on Windows:

```bash
.venv\Scripts\activate
```

**Exam point:** Virtual environments improve dependency isolation and reduce package conflicts.

---

# LECTURE 2 — WHY MLOPS? FROM NOTEBOOK TO REAL USERS

## 1. Why Do We Need MLOps?

A machine learning model may work perfectly in a notebook but fail after deployment because of:

1. Different environments.
2. Changing production data.
3. Model performance degradation.
4. Dependency conflicts.
5. Deployment failures.

**Easy explanation:** Notebook mein tumhare system par model chal raha hai. Lekin real user ke system ya cloud par dependencies missing ho sakti hain. Aur kuch months baad real-world data change ho sakta hai, jis se predictions inaccurate ho sakti hain.

MLOps in problems ko systematically handle karta hai.

**Exam-ready answer:** MLOps is required to make machine learning systems reliable in production by managing dependencies, reproducibility, deployment, versioning and continuous monitoring.

## 2. Three Promises of MLOps

| Promise | Meaning | Easy Explanation |
|---|---|---|
| Repeatable | Same code, data and environment should reproduce results | Same setup se experiment dobara run karne par comparable result mile |
| Reachable | Model should be accessible to users | Users API/application ke through model use kar saken |
| Watched | Model and application should be monitored | Model ki performance continuously check ho |

### Remember these three words

- Repeatable = Reproduce
- Reachable = Accessible
- Watched = Monitor

**Exam-ready answer:** The three promises of MLOps are Repeatable, Reachable and Watched. They ensure reproducible experiments, accessible deployed models and continuous monitoring of production performance.

## 3. Machine Learning Lifecycle

**Flow:**

`Collect Data → Build Features → Train → Evaluate → Deploy → Monitor → Collect Data`

### Explanation

1. **Collect Data:** Raw data gather karna.
2. **Build Features:** Raw data ko useful input variables mein convert karna.
3. **Train:** Collected data se ML model train karna.
4. **Evaluate:** Metrics ke through model ki performance check karna.
5. **Deploy:** Model ko real users ke liye available karna.
6. **Monitor:** Production mein data aur model performance check karna.
7. **Collect Data:** New production data collect karke improvement ya retraining karna.

**Important:** ML lifecycle ek continuous cycle hai, one-time process nahi.

### Food Delivery Example

- Collect Data: Previous food deliveries ka data.
- Build Features: Distance, traffic, rain.
- Train: Delivery-time prediction model train karna.
- Evaluate: MAE aur RMSE check karna.
- Deploy: API ke through model available karna.
- Monitor: Predictions accurate hain ya nahi check karna.
- Collect Data: New delivery records collect karna.

## 4. DevOps vs MLOps

| DevOps | MLOps |
|---|---|
| Focuses on software development and operations | Focuses on ML development and operations |
| Versions source code | Versions code, data and models |
| Tests software functionality | Tests software and model quality |
| Monitors application performance | Monitors application and model performance |
| Handles software deployment | Handles model deployment and retraining |

### Easy Explanation

Normal software mein code change hone se output change ho sakta hai.

ML mein output code ke saath training data aur model par bhi depend karta hai. Isliye MLOps mein code, data aur model teeno manage karne padte hain.

**Exam-ready answer:** DevOps manages software development, testing and deployment, whereas MLOps extends these practices to machine learning systems by managing code, datasets, models, model evaluation and continuous monitoring.

## 5. Data Drift

**Definition:** Data Drift occurs when the statistical distribution of incoming production data changes compared to the training data.

### Easy Example

Model ko mostly normal traffic wale data par train kiya gaya tha.

Lekin production mein ab heavy traffic wale orders zyada aane lage.

Matlab model ko milne wale input data ka pattern change ho gaya. This is called Data Drift.

**Exam point:** Data drift can reduce prediction accuracy, but drift alone does not always mean that model performance has degraded.

## 6. Model Degradation

Model degradation means a decrease in a machine learning model's predictive performance over time.

### Easy Example

Pehle model ki MAE 2 minutes thi. Kuch months baad MAE 7 minutes ho gayi.

Matlab predictions pehle se less accurate ho gayi hain. This is model degradation.

### Data Drift vs Model Degradation

| Data Drift | Model Degradation |
|---|---|
| Input data distribution changes | Predictive performance decreases |
| Can be detected by comparing data distributions | Requires performance evaluation |
| Does not always mean accuracy has decreased | Directly indicates worse model performance |

**Remember:** Drift input data ke change ko batata hai. Degradation model ki performance kharab hone ko batata hai.

## 7. Why is Monitoring Important?

Monitoring is important because it:

1. Detects changes in production data.
2. Identifies declining model performance.
3. Helps decide when retraining is required.
4. Maintains reliability of the deployed model.

---

# LECTURE 3 — FIRST PREDICTIONS AND MODEL EVALUATION

## 1. Regression vs Classification

### Regression

Regression is a supervised learning technique used to predict continuous numerical values.

Example: Predicting delivery time = 35 minutes.

### Classification

Classification is a supervised learning technique used to predict discrete class labels or categories.

Example: Predicting whether an order will be Late or On-time.

| Regression | Classification |
|---|---|
| Predicts numerical values | Predicts categories or labels |
| Output is continuous | Output is a class |
| Example: 35 minutes | Example: Late / On-time |
| MAE, RMSE | Accuracy, Precision, Recall |

**Memory trick:** Regression = Number; Classification = Category.

## 2. Train-Test Split

Train-test split means dividing a dataset into two parts:

- **Training Set:** Used to train the model.
- **Testing Set:** Used to evaluate the model on unseen data.

### Example

Suppose we have 600 rows and use an 80:20 split.

- Training data = 480 rows.
- Testing data = 120 rows.

**Why do we need it?**

Agar hum model ko sirf training data par test karenge, toh pata nahi chalega ki model unseen data par kitna achha perform karta hai.

### Python Code

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

### What is random_state=42?

It ensures that the same random train-test split can be reproduced across runs.

**Exam point:** Reproducibility means obtaining the same split when the same data and random state are used.

## 3. Overfitting

**Definition:** Overfitting occurs when a model learns the training data too closely, including noise, and performs poorly on unseen data.

### Easy Example

Suppose:

- Training error = 0
- Testing error = 3.43

Model ne training examples almost perfectly memorise kar liye, lekin new data par achha perform nahi kiya.

Iska matlab model ne general pattern seekhne ke bajaye training data ko memorise kar liya.

### Prevention of Overfitting

1. Limit model complexity.
2. Use proper train-test validation.
3. Apply regularization.
4. Use more representative training data.

**Exam-ready answer:** Overfitting is a condition in which a model performs very well on training data but poorly on unseen data because it has learned noise or specific patterns instead of general relationships.

## 4. Data Leakage

**Definition:** Data leakage occurs when information from testing data or future information improperly influences model training.

### Easy Example

Suppose tumne complete dataset par scaling apply kar di aur uske baad train-test split kiya.

Ab test data ki information bhi preprocessing ke through training process ko influence kar sakti hai.

Isse evaluation unfairly optimistic ho sakta hai.

### Prevention

1. Split data before fitting preprocessing steps.
2. Fit scalers and transformations only on training data.
3. Keep test data separate until final evaluation.

### Overfitting vs Data Leakage

| Overfitting | Data Leakage |
|---|---|
| Model memorises training data | Unfair information enters training |
| Performs poorly on unseen data | Can produce unrealistically good evaluation results |
| Caused by excessive learning of training patterns/noise | Caused by incorrect data handling |

**Memory trick:** Overfitting = Memorisation; Leakage = Information contamination.

## 5. Evaluation Metrics

Evaluation metrics help us measure how accurately a model makes predictions.

### A. MAE — Mean Absolute Error

**Definition:** MAE measures the average absolute difference between actual and predicted values.

Formula:

`MAE = (1/n) × Σ |Actual - Predicted|`

### Example

Actual = [10, 20, 30]

Predicted = [12, 18, 33]

Step 1: Calculate absolute errors.

- |10 - 12| = 2
- |20 - 18| = 2
- |30 - 33| = 3

Step 2: Calculate average.

`MAE = (2 + 2 + 3) / 3 = 2.33`

**Interpretation:** Model ki prediction average 2.33 units se off hai.

**Important:** Lower MAE means better prediction performance.

### B. RMSE — Root Mean Squared Error

**Definition:** RMSE measures prediction error by taking the square root of the average squared differences between actual and predicted values.

Formula:

`RMSE = √[(1/n) × Σ(Actual - Predicted)²]`

### Easy Explanation

MAE mein hum errors ka absolute value lete hain.

RMSE mein hum errors ko square karte hain. Is wajah se large errors ko zyada penalty milti hai.

**Important points:**

- RMSE is sensitive to large errors.
- Lower RMSE is better.
- RMSE is always greater than or equal to MAE for the same set of errors.

### MAE vs RMSE

| MAE | RMSE |
|---|---|
| Uses absolute errors | Uses squared errors |
| Less sensitive to large errors | More sensitive to large errors |
| Easy to interpret | Penalises large errors more |
| Lower is better | Lower is better |

### C. Baseline Model

**Definition:** A baseline model is a simple reference model used to compare the performance of more advanced ML models.

### Example

Food delivery system mein baseline model har order ke liye average delivery time predict karta hai.

Suppose:

- Baseline MAE = 10.32
- Linear Regression MAE = 1.92

Linear Regression baseline se better perform kar raha hai.

**Important:** A useful ML model should perform better than a reasonable baseline.

### D. Classification Metrics

#### Accuracy

Accuracy measures the fraction of total predictions that are correct.

`Accuracy = (TP + TN) / (TP + TN + FP + FN)`

#### Precision

Precision tells us: Out of all positive predictions, how many were actually positive?

`Precision = TP / (TP + FP)`

Example: Model ne 100 orders ko Late predict kiya, lekin sirf 80 actually late the.

Precision = 80/100 = 0.8 = 80%.

#### Recall

Recall tells us: Out of all actual positive cases, how many were correctly identified?

`Recall = TP / (TP + FN)`

Example: Actually 100 orders late the, model ne 90 ko correctly late identify kiya.

Recall = 90/100 = 90%.

### Confusion Matrix Terms

| Term | Meaning |
|---|---|
| TP — True Positive | Actual positive, predicted positive |
| TN — True Negative | Actual negative, predicted negative |
| FP — False Positive | Actual negative, predicted positive |
| FN — False Negative | Actual positive, predicted negative |

**Important:** Accuracy can be misleading for imbalanced datasets. For example, if 95% orders are on-time, a model predicting every order as on-time gets 95% accuracy but fails to identify late orders.

---

# LECTURE 4 — MACHINE LEARNING ALGORITHMS

## 1. Logistic Regression

**Definition:** Logistic Regression is a supervised learning algorithm primarily used for classification. It predicts the probability of a class using a sigmoid function.

### Easy Explanation

Model probability predict karta hai ki order Late hoga ya On-time.

Example:

- Predicted probability = 0.8
- Threshold = 0.5
- Since 0.8 > 0.5, prediction = Late.

### Important Points

1. Used for classification.
2. Predicts class probabilities.
3. Uses sigmoid function.
4. Common classification threshold is 0.5.

**Remember:** Despite its name, Logistic Regression is primarily used for classification, not regression.

## 2. K-Nearest Neighbors (KNN)

**Definition:** KNN is a supervised learning algorithm that predicts the output of a new data point using its K nearest neighbours.

### Easy Explanation

Socho tumhe ek unknown student ka result predict karna hai. Tum uske aas-paas ke similar students ko dekhoge.

Agar majority students pass hain, toh classification mein new student ko Pass predict kar sakte ho.

### Important Points

1. Finds K nearest data points.
2. Uses majority voting for classification.
3. Uses average of neighbours for regression.
4. Uses distance calculations.
5. Sensitive to feature scaling.

**Why scaling is important?**

Agar distance km mein hai aur preparation time minutes mein, toh large numerical range wali feature distance calculation ko dominate kar sakti hai.

## 3. Support Vector Machine (SVM)

**Definition:** SVM is a supervised learning algorithm that finds a decision boundary which maximizes the margin between different classes.

### Easy Explanation

Suppose graph par Late aur On-time orders ke points hain.

SVM unke beech ek boundary draw karta hai jo dono classes ke beech maximum possible margin maintain kare.

### Important Points

1. Finds a decision boundary.
2. Maximizes the margin between classes.
3. Support vectors are the closest data points to the decision boundary.
4. Kernels help classify non-linear data.

**Remember:** SVM = Maximum Margin Classifier.

## 4. Decision Tree

**Definition:** A Decision Tree is a supervised learning algorithm that makes predictions using a tree-like structure of conditions and decisions.

### Structure

- Root Node: Starting decision.
- Internal Nodes: Conditions or tests.
- Branches: Outcomes of conditions.
- Leaf Nodes: Final predictions.

### Easy Example

```text
          Traffic High?
          /          \
        Yes           No
        /              \
   Rainy?            Predict
    /   \            25 min
  Yes   No
   |     |
  50    35
  min   min
```

### What is max_depth?

`max_depth` controls the maximum depth of a decision tree.

It helps control model complexity and reduce overfitting.

## 5. Random Forest

**Definition:** Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction performance and robustness.

### Easy Explanation

Ek decision tree ki prediction galat ho sakti hai.

Random Forest multiple trees ki predictions combine karta hai:

- Classification: Majority voting.
- Regression: Averaging.

### Important Points

1. Combines multiple decision trees.
2. Uses ensemble learning.
3. Classification uses majority voting.
4. Regression uses averaging.
5. Usually more robust than a single decision tree.

### Decision Tree vs Random Forest

| Decision Tree | Random Forest |
|---|---|
| Uses a single tree | Uses multiple trees |
| Can easily overfit | Generally more robust |
| Simple and easy to interpret | Less interpretable |
| Makes prediction using one tree | Combines predictions from multiple trees |

## 6. Supervised vs Unsupervised Learning

### Supervised Learning

Supervised learning uses labelled data, where input and correct output are available during training.

Examples:

- Regression.
- Classification.

### Unsupervised Learning

Unsupervised learning uses unlabelled data to identify hidden patterns or groups.

Example: Customer clustering.

| Supervised | Unsupervised |
|---|---|
| Uses labelled data | Uses unlabelled data |
| Learns input-output relationships | Finds hidden patterns |
| Regression and Classification | Clustering |
| Example: Predict delivery time | Example: Group similar customers |

## 7. K-Means Clustering

**Definition:** K-Means is an unsupervised learning algorithm that divides data into K clusters based on similarity.

### Easy Explanation

Suppose ek food delivery company ke paas customers ka data hai.

Company customers ko spending aur order frequency ke basis par groups mein divide karna chahti hai.

K-Means similar customers ko same cluster mein group kar sakta hai.

### Steps of K-Means

1. Choose the number of clusters K.
2. Initialize K centroids.
3. Assign every data point to its nearest centroid.
4. Recalculate each centroid using the mean of its assigned points.
5. Repeat assignment and centroid calculation until the clusters stabilize.

### Important Points

- K determines the number of clusters.
- Feature scaling is important because K-Means uses distance.
- Does not require labelled data.
- Does not directly provide classification accuracy without ground-truth labels.

## 8. Model Comparison Using MAE

Lecture example:

| Model | MAE |
|---|---:|
| Always Guess Average (Baseline) | 10.32 |
| Linear Regression | 1.92 |
| Random Forest | 2.43 |
| KNN | 2.91 |
| Decision Tree | 3.22 |
| SVR | 3.70 |

### Conclusion

Linear Regression performed best on this particular generated dataset because it had the lowest MAE of 1.92.

**Important:** Lower MAE indicates better performance for this regression comparison.

**Exam trap:** Do not write that Linear Regression is always better than Random Forest. The best model depends on the dataset and evaluation results.

---

# LECTURE 5 — GIT FOR CODE VERSIONING

## 1. What is Git?

**Definition:** Git is a distributed version control system used to track changes in source code and collaborate with other developers.

### Easy Explanation

Socho tum apne project mein daily changes kar rahe ho.

Agar aaj ka change galat ho gaya, toh tumhe purane working version par wapas jaana ho sakta hai.

Git project ke changes aur history track karta hai.

## 2. Three Main Areas in Git

**Flow:**

`Working Directory → Staging Area → Repository`

### A. Working Directory

The working directory is where project files are created and modified.

Easy: Jahan tum actual coding karte ho.

### B. Staging Area

The staging area contains the changes selected for the next commit.

Easy: Tum decide karte ho ki kaunse changes next save mein include honge.

### C. Repository

The repository stores committed snapshots and project history.

Easy: Yahan committed changes ki history maintain hoti hai.

**Remember:** Add = Stage; Commit = Save Snapshot.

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

### Basic Git Workflow

```bash
git init
git status
git add app.py
git commit -m "Add delivery prediction logic"
git log --oneline
```

## 4. Git vs GitHub

| Git | GitHub |
|---|---|
| Version control tool | Cloud-based code hosting platform |
| Works locally | Hosts remote repositories |
| Tracks changes and commits | Supports collaboration and code review |

**Remember:** Git is the tool; GitHub is a platform that hosts Git repositories.

## 5. What is a Commit?

A commit is a saved snapshot of the staged changes in a Git repository.

Example:

```bash
git add app.py
git commit -m "Add delivery time prediction logic"
```

### Good Commit Messages

A good commit message clearly explains what change was made.

Good: `Add delivery prediction logic`

Bad: `update`, `final`, `changes`

## 6. Branching

**Definition:** A branch is an independent line of development in a Git repository.

### Easy Explanation

Suppose main branch mein working project hai. Tumhe login feature add karna hai.

Tum separate branch bana sakte ho, jahan login feature develop karoge without disturbing the main codebase.

```bash
git switch -c feature-login
```

**Benefits:**

1. Independent development.
2. Main code remains undisturbed.
3. Multiple developers can work on different features.

## 7. Pull Request (PR)

**Definition:** A Pull Request is a request to merge changes from one branch into another branch.

### Easy Explanation

Feature branch par kaam complete karne ke baad developer PR create karta hai, jisse team changes review kar sake aur approve hone ke baad merge kar sake.

**Benefits:**

1. Code review.
2. Collaboration.
3. Discussion.
4. Finding bugs before merging.

**Important:** A Pull Request is a collaboration and review mechanism commonly provided by platforms like GitHub.

## 8. Merge Conflict

**Definition:** A merge conflict occurs when Git cannot automatically combine changes from different branches.

### Easy Example

Developer A ne `app.py` ki same line change ki.

Developer B ne bhi usi line ko different value se change kiya.

Git automatically decide nahi kar sakta ki kaunsa change correct hai. This creates a merge conflict.

### Conflict Markers

```text
<<<<<<< HEAD
Current branch changes
=======
Incoming branch changes
>>>>>>> feature
```

### Resolution Steps

1. Open the conflicting file.
2. Identify conflicting sections.
3. Select or combine the correct changes.
4. Remove conflict markers.
5. Stage the resolved file.
6. Commit the resolution.

```bash
git add app.py
git commit -m "Resolve merge conflict"
```

## 9. Git and Jupyter Notebooks

Jupyter Notebook files (`.ipynb`) store:

1. Code cells.
2. Outputs.
3. Charts.
4. Execution counts.
5. Metadata.

### Best Practice

Clear unnecessary notebook outputs before committing.

**Why?**

- Keeps files clean.
- Reduces unnecessary file size.
- Makes Git history easier to review.

## 10. .gitignore

**Definition:** `.gitignore` specifies files and folders that Git should ignore.

Example:

```text
.venv/
__pycache__/
.env
data/
```

### Why is it important?

- Prevents unnecessary files from entering the repository.
- Helps avoid committing secret files.
- Keeps repository clean.

**Important exam point:** `.gitignore` does not automatically untrack files that are already tracked by Git.

---

# LECTURE 6 — DVC: DATA VERSION CONTROL

## 1. Why Does Git Alone Fail for Large Datasets?

Git is mainly designed for source code and text changes, not for managing large and frequently changing datasets efficiently.

### Problems

1. Large datasets increase repository size.
2. Every committed version remains in Git history.
3. Cloning becomes slower.
4. Data differences are difficult to review.
5. Deleting a file does not remove its previous committed versions.

### Example

Suppose a dataset is 400 MB.

If five versions are committed, repository history can become very large even if the latest dataset is small or deleted.

**Conclusion:** Git is suitable for code versioning, but a dedicated data versioning tool is useful for large datasets.

## 2. What is DVC?

**Full Form:** Data Version Control.

**Definition:** DVC is a version control tool used to manage large datasets and ML-related files separately from Git while maintaining their version history.

### Cloakroom Analogy

Socho tum airport par luggage deposit karte ho.

- Git = Keeps the receipt in its history.
- DVC cache/storage = Keeps the actual luggage/data.
- `.dvc` file = Small receipt that identifies the exact dataset version.

Git tracks the small receipt, while DVC manages the actual data.

## 3. Git vs DVC

| Git | DVC |
|---|---|
| Tracks source code | Manages large datasets |
| Stores `.dvc` receipt in Git | Stores actual data in cache/storage |
| Tracks code history | Tracks dataset versions |
| `git checkout` restores Git metadata | `dvc checkout` restores corresponding data |

**Remember:** Git = Code; DVC = Data.

## 4. DVC Initialization

Command:

```bash
dvc init
```

### What does it do?

Initializes DVC inside an existing Git repository.

It creates configuration files such as:

- `.dvc/`
- `.dvcignore`

These small configuration files can be committed to Git.

**Important:** Run `dvc init` inside a Git repository.

## 5. Tracking a Dataset Using DVC

Command:

```bash
dvc add data/delivery_times.csv
```

### What happens?

1. DVC manages the actual dataset in its cache.
2. Creates a small `.dvc` tracking file.
3. Updates `.gitignore` so that the raw dataset is not committed directly to Git.

Example:

```text
data/
    delivery_times.csv
    delivery_times.csv.dvc
```

The `.dvc` file acts as a receipt for the dataset version.

## 6. DVC Push and Pull

### dvc push

Uploads DVC-managed data to configured remote storage.

```bash
dvc push
```

### dvc pull

Downloads DVC-managed data from configured remote storage.

```bash
dvc pull
```

**Remember:**

- Push = Upload.
- Pull = Download.

## 7. Understanding the .dvc Receipt

Example:

```yaml
outs:
- md5: ccd4653d50a9b58b3d540335c0f31796
  size: 10783
  hash: md5
  path: delivery_times.csv
```

### Meaning of Fields

| Field | Meaning |
|---|---|
| md5 | Fingerprint of file contents |
| size | File size in bytes |
| hash | Hash algorithm used |
| path | Dataset file path |

### What is MD5 Fingerprint?

MD5 is a hash function that generates a fingerprint based on file contents.

Even a small content change normally produces a different fingerprint.

**Easy Explanation:** Dataset ka digital identity card samajh lo. DVC is fingerprint ki help se dataset version identify karta hai.

## 8. Creating a New Dataset Version

Suppose tumne CSV mein new rows add ki.

Ab dataset ka fingerprint change ho sakta hai.

Run:

```bash
dvc add data/delivery_times.csv

git add data/delivery_times.csv.dvc

git commit -m "Update dataset version"
```

### What happened?

1. `dvc add` updates the DVC tracking file.
2. Git stages the updated receipt.
3. Git commit saves the new dataset-version reference in history.

**Important:** Dataset modify karne ke baad dobara `dvc add` karna zaroori hai.

## 9. Restoring an Old Dataset Version

This is one of the most important DVC concepts.

Suppose Git history has two commits:

| Git Commit | Fingerprint | Rows |
|---|---|---:|
| `53547ab` | `ccd4653d...` | 600 |
| `6187ffb` | `71a3d897...` | 650 |

Tumhe 600 rows wala old dataset restore karna hai.

### Step 1: Restore Git Receipt

```bash
git checkout 53547ab
```

This restores the old `.dvc` receipt from Git history.

### Step 2: Restore Actual Dataset

```bash
dvc checkout
```

This restores the dataset corresponding to the receipt.

### Complete Flow

```text
Git checkout
     |
     v
Old .dvc receipt restored
     |
     v
DVC checkout
     |
     v
Matching dataset restored
```

### Most Important Exam Point

Running only `git checkout` changes the receipt, not necessarily the actual dataset.

Both commands are required:

- `git checkout` = Restores the dataset reference.
- `dvc checkout` = Restores the actual dataset.

## 10. Common DVC Mistakes

| Mistake | Why is it wrong? |
|---|---|
| Running `dvc add` but not committing the receipt | Dataset version reference is not saved in Git history |
| Forcing raw CSV into Git using `git add -f` | Defeats the purpose of DVC |
| Deleting `.dvc/cache` | Can remove locally available old data versions |
| Running `dvc init` outside Git repository | DVC initialization requires a Git repository |
| Editing CSV but not running `dvc add` again | Receipt will not represent the latest dataset |

---

# IMPORTANT DIFFERENCES — FINAL REVISION

## 1. Regression vs Classification

| Regression | Classification |
|---|---|
| Predicts numbers | Predicts categories |
| Continuous output | Discrete output |
| Example: 35 minutes | Example: Late / On-time |

## 2. Overfitting vs Data Leakage

| Overfitting | Data Leakage |
|---|---|
| Memorises training data | Unfair information enters training |
| Poor performance on unseen data | Can produce misleading evaluation |
| Caused by excessive model complexity or learning noise | Caused by incorrect data handling |

## 3. MAE vs RMSE

| MAE | RMSE |
|---|---|
| Uses absolute errors | Uses squared errors |
| Less sensitive to large errors | More sensitive to large errors |
| Average absolute error | Root mean squared error |

## 4. Data Drift vs Model Degradation

| Data Drift | Model Degradation |
|---|---|
| Input distribution changes | Model performance decreases |
| Input-data related | Prediction-quality related |
| May or may not reduce accuracy | Indicates reduced performance |

## 5. Supervised vs Unsupervised Learning

| Supervised | Unsupervised |
|---|---|
| Labelled data | Unlabelled data |
| Regression and classification | Clustering |
| Learns input-output relationship | Finds hidden patterns |

## 6. Decision Tree vs Random Forest

| Decision Tree | Random Forest |
|---|---|
| Single tree | Multiple trees |
| Can overfit easily | Generally more robust |
| Easier to interpret | Less interpretable |

## 7. Git vs GitHub

| Git | GitHub |
|---|---|
| Version control tool | Code hosting platform |
| Tracks changes locally | Hosts remote repositories |
| Maintains commit history | Supports collaboration and code review |

## 8. Git vs DVC

| Git | DVC |
|---|---|
| Tracks code | Manages large datasets |
| Tracks source history | Tracks data versions |
| Stores code and small metadata | Manages data in cache/remote storage |

---

# IMPORTANT FORMULAS

### 1. MAE

`MAE = (1/n) × Σ |yᵢ - ŷᵢ|`

### 2. RMSE

`RMSE = √[(1/n) × Σ(yᵢ - ŷᵢ)²]`

### 3. Accuracy

`Accuracy = (TP + TN) / (TP + TN + FP + FN)`

### 4. Precision

`Precision = TP / (TP + FP)`

### 5. Recall

`Recall = TP / (TP + FN)`

**Remember:** Lower MAE and RMSE indicate better regression performance.

---

# EXAM ANSWER-WRITING STRATEGY

## For 2 Marks

Write:
1. Correct definition.
2. One important feature or example.

Example: What is DVC?

DVC stands for Data Version Control. It is used to manage and version large datasets separately from Git while maintaining dataset version references in Git.

## For 6 Marks

Write:
1. Definition.
2. Explanation in 3–4 points.
3. Suitable example.
4. Diagram or comparison table wherever applicable.
5. Short conclusion.

## For 8 Marks

Write:
1. Introduction/definition.
2. Detailed working or steps.
3. Architecture/flow diagram.
4. Suitable real-world example.
5. Benefits and important limitations.
6. Conclusion.

---

# FINAL MODULE 1 MEMORY SHEET

| Topic | One-Line Recall |
|---|---|
| MLOps | Reliable ML in production |
| Repeatable | Reproduce the same result |
| Reachable | Model available to users |
| Watched | Monitor model performance |
| ML Lifecycle | Collect → Features → Train → Evaluate → Deploy → Monitor |
| Regression | Predict a number |
| Classification | Predict a class |
| Train-Test Split | Training and unseen testing data |
| Overfitting | Memorises training data |
| Data Leakage | Unfair information enters training |
| MAE | Average absolute error |
| RMSE | Penalises large errors more |
| Baseline | Simple reference model |
| Logistic Regression | Classification using probability |
| KNN | Nearest neighbours vote/average |
| SVM | Maximum-margin boundary |
| Decision Tree | Tree-based decisions |
| Random Forest | Multiple decision trees |
| K-Means | Unsupervised clustering |
| Git | Tracks code history |
| GitHub | Hosts remote repositories |
| Working Directory | Modify files |
| Staging Area | Select changes for commit |
| Repository | Stores committed history |
| Branch | Separate development line |
| PR | Request to merge changes |
| Merge Conflict | Conflicting changes need manual resolution |
| .gitignore | Excludes selected files from Git |
| DVC | Versions large datasets |
| .dvc Receipt | Reference to dataset version |
| MD5 | Dataset fingerprint |
| dvc add | Track/update dataset |
| dvc push | Upload dataset to remote |
| dvc pull | Download dataset from remote |
| git checkout | Restore Git receipt |
| dvc checkout | Restore actual dataset |

---

# FINAL TAKEAWAY — MODULE 1

MLOps makes machine learning systems **Repeatable, Reachable and Watched**.

We build and evaluate ML models using appropriate algorithms and metrics. Git manages source-code history, while DVC manages large dataset versions.

Together, these practices help reproduce ML experiments using the correct code and data versions and make machine learning applications reliable in production.

**Module 1 complete: Lectures 1–6.**
