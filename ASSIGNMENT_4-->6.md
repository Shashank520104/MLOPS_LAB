# SCSE3040 — MLOps
# MODULE 1: ASSIGNMENT ANSWERS
## Lecture 4, Lecture 5 & Lecture 6

---

# LECTURE 4 — A TOOLBOX OF MODELS: MEASURE, DON'T GUESS

## SECTION A — THREE CLASSIFIERS

### Q1. Explain Logistic Regression and how it performs classification.

**Answer:**

Logistic Regression is a supervised machine learning algorithm used for classification.

- It predicts the probability of a particular class.
- It uses the sigmoid function to convert output into a probability between 0 and 1.
- A threshold, commonly 0.5, is used to assign the final class.

Example:
- Probability = 0.8 → Class 1.
- Probability = 0.3 → Class 0.

It is commonly used for binary classification problems.

### Q2. Explain K-Nearest Neighbors (KNN). Why is feature scaling important?

**Answer:**

K-Nearest Neighbors is a supervised learning algorithm that predicts the class of a new data point using its K nearest training points.

Steps:
1. Choose the value of K.
2. Calculate distances between the new point and training points.
3. Select the K nearest neighbours.
4. Use majority voting to determine the class.

Feature scaling is important because KNN uses distance calculations. Features with larger numerical ranges may dominate the distance calculation.

### Q3. Explain Support Vector Machine (SVM).

**Answer:**

Support Vector Machine is a supervised learning algorithm used mainly for classification.

- It finds the best decision boundary (hyperplane) between classes.
- It tries to maximize the margin between the classes.
- Support vectors are the data points closest to the decision boundary.
- Kernel functions help SVM handle non-linear classification problems.

---

## SECTION B — TREES AND FORESTS

### Q1. Differentiate Decision Tree and Random Forest.

**Answer:**

| Decision Tree | Random Forest |
|---|---|
| Uses a single decision tree | Uses multiple decision trees |
| Easier to understand | More complex to interpret |
| Can easily overfit | Usually reduces overfitting |
| Makes prediction using one tree | Uses voting or averaging |

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction performance.

### Q2. Compare Linear Regression and Random Forest using the lecture's MAE results. Which performs better?

**Answer:**

The lecture provides the following results:

| Model | MAE |
|---|---:|
| Linear Regression | 1.92 |
| Random Forest | 2.43 |

Linear Regression performs better because it has a lower MAE.

Lower MAE indicates smaller average prediction errors.

**Conclusion:** Linear Regression is the better model for this particular dataset.

### Q3. Explain how the depth of a Decision Tree affects its performance. How can overfitting be controlled?

**Answer:**

The depth of a Decision Tree controls how many levels of decisions the tree can make.

- A shallow tree may underfit because it cannot learn enough patterns.
- A very deep tree may overfit by memorising training data.
- `max_depth` limits the maximum depth of the tree.

Overfitting can be controlled by:
1. Limiting tree depth.
2. Setting minimum samples per leaf.
3. Pruning unnecessary branches.
4. Evaluating performance on unseen test data.

Example Python code:

```python
from sklearn.tree import DecisionTreeRegressor

model = DecisionTreeRegressor(max_depth=5, random_state=42)
model.fit(X_train, y_train)

predictions = model.predict(X_test)
```

---

## SECTION C — CLUSTERING WITHOUT LABELS

### Q1. Differentiate supervised and unsupervised learning with examples.

**Answer:**

| Supervised Learning | Unsupervised Learning |
|---|---|
| Uses labelled data | Uses unlabelled data |
| Learns input-output relationships | Finds hidden patterns |
| Used for regression and classification | Used for clustering |
| Example: Predict delivery time | Example: Group customers |

### Q2. Explain the working of K-Means clustering.

**Answer:**

K-Means is an unsupervised learning algorithm used to divide data into K clusters based on similarity.

Steps:
1. Select the number of clusters K.
2. Initialize K centroids.
3. Assign each data point to its nearest centroid.
4. Recalculate centroids using the mean of assigned points.
5. Repeat until clusters stabilize.

It groups similar data points into the same cluster.

### Q3. Explain why feature scaling is important in K-Means. How can different values of K be tested?

**Answer:**

K-Means uses distance calculations to assign data points to clusters.

If features have different numerical ranges, larger-scale features may dominate the distance calculation.

Feature scaling brings features to comparable ranges and improves clustering.

Different K values can be tested using the Elbow Method. The value of K is selected by observing where the reduction in within-cluster sum of squares (WCSS) starts slowing down.

Example Python code:

```python
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

for k in [2, 3, 4]:
    model = KMeans(n_clusters=k, random_state=42, n_init=10)
    model.fit(X_scaled)

    print(k, model.inertia_)
```

`inertia_` represents the within-cluster sum of squared distances.

**Note:** Exact clustering results depend on the actual dataset.

---

# LECTURE 5 — THE SHOPKEEPER'S LEDGER: GIT FOR CODE

## SECTION A — GIT BASICS

### Q1. Explain the three main areas of Git.

**Answer:**

Git has three main areas:

1. Working Directory: Contains files where developers make changes.
2. Staging Area: Contains changes selected for the next commit.
3. Repository: Stores committed snapshots and project history.

Flow:

Working Directory → Staging Area → Repository

Commands:

```bash
git status
git add app.py
git commit -m "Add prediction logic"
```

### Q2. Explain the difference between Git and GitHub.

**Answer:**

| Git | GitHub |
|---|---|
| Distributed version control system | Cloud-based code hosting platform |
| Tracks changes locally | Hosts remote repositories |
| Manages commits and branches | Supports collaboration and code reviews |

Git manages version history, while GitHub makes it easier for developers to collaborate.

### Q3. Why are meaningful commit messages important? Show how to commit a change.

**Answer:**

Meaningful commit messages describe what changed and why.

They help developers:
- Understand project history.
- Identify changes easily.
- Debug problems.
- Collaborate efficiently.

Example:

```bash
git add train.py
git commit -m "Add delivery time training logic"
git log --oneline
```

Avoid vague commit messages such as `update`, `final` or `changes`.

---

## SECTION B — COLLABORATIVE WORKFLOWS

### Q1. Explain Git branching and Pull Requests.

**Answer:**

A branch is an independent line of development that allows developers to work on features without disturbing the main codebase.

A Pull Request (PR) is a request to merge changes from one branch into another after review.

Workflow:

```bash
git switch -c feature-login

# Make code changes

git add .
git commit -m "Add login feature"

git push -u origin feature-login
```

After pushing, create a Pull Request on GitHub.

Benefits:
- Code review.
- Team collaboration.
- Bug detection.
- Safer merging.

### Q2. What happens when two developers push changes to the same branch and a push is rejected? Explain how to resolve it.

**Answer:**

A push may be rejected when the remote branch contains commits that are missing from the local branch. This is called a non-fast-forward rejection.

Resolution:

```bash
git pull --rebase origin main

# Resolve conflicts if required

git add .
git rebase --continue

git push origin main
```

The developer first integrates remote changes and then pushes the updated local commits.

### Q3. What is a merge conflict? Explain its resolution.

**Answer:**

A merge conflict occurs when Git cannot automatically combine changes from different branches.

Resolution steps:

1. Open the conflicting file.
2. Identify the conflicting changes.
3. Choose or combine the correct changes.
4. Remove conflict markers.
5. Stage the resolved file.
6. Complete the merge.

Example conflict markers:

```text
<<<<<<< HEAD
Current branch changes
=======
Incoming branch changes
>>>>>>> feature
```

After resolving:

```bash
git add app.py
git commit -m "Resolve merge conflict"
```

---

## SECTION C — NOTEBOOKS AND SCRIPTS

### Q1. Why should unnecessary outputs be cleared before committing Jupyter Notebooks?

**Answer:**

Jupyter Notebook (`.ipynb`) files store code, outputs, charts, execution counts and metadata.

Unnecessary outputs can:
- Increase file size.
- Create noisy Git diffs.
- Make code reviews difficult.
- Store outdated results.

Therefore, unnecessary outputs should be cleared before committing notebooks.

### Q2. Write a suitable `.gitignore` file for an ML project. Why is it required?

**Answer:**

`.gitignore` specifies files and folders that Git should ignore.

Example:

```text
.venv/
__pycache__/
.env
data/delivery_times.csv
*.pkl
.ipynb_checkpoints/
```

It prevents unnecessary, generated or sensitive files from being committed.

Important: `.gitignore` does not automatically untrack files already tracked by Git.

### Q3. Explain how to check whether the correct files are tracked and commit the required ML project files.

**Answer:**

Use:

```bash
git status
git ls-files
```

- `git status` shows modified, staged and untracked files.
- `git ls-files` lists files currently tracked by Git.

Then stage and commit required files:

```bash
git add train.py README.md .gitignore

git commit -m "Add training script and project documentation"

git log --oneline
```

Large datasets and generated model files should be managed using the appropriate storage/versioning approach rather than blindly committing them to Git.

---

# LECTURE 6 — THE CLOAKROOM RECEIPT: VERSIONING DATA WITH DVC

## SECTION A — WHY GIT ALONE FAILS FOR DATA

### Q1. Give two reasons Git alone is the wrong home for a growing dataset. Why does deleting a large committed file not make the repository small again?

**Answer:**

1. Large datasets increase repository size and make cloning and pushing slower.
2. Git stores every committed version of a file, creating storage overhead.

Deleting a file only removes it from the latest version. Previous committed copies remain in Git history, so the repository does not become smaller.

### Q2. A teammate's repository takes 25 minutes to clone because five versions of a 400 MB dataset were committed and later deleted. Explain why cloning is still slow and name the tool that prevents this.

**Answer:**

Git stores previous committed versions even after a file is deleted. Therefore, the repository still contains large dataset versions in its history, making cloning slow. DVC (Data Version Control) prevents this by managing large datasets separately from Git.

### Q3. Run `git ls-files`, identify files that cannot be regenerated from code, write a three-line README note and commit it.

**Answer:**

First execute:

```bash
git ls-files
```

This lists all files tracked by Git.

Three-line README note:

```text
Dataset location: data/delivery_times.csv (managed with DVC).
Git tracks the DVC receipt, not the actual large dataset.
After cloning, configure the DVC remote and run dvc pull to retrieve the dataset.
```

Commit:

```bash
git add README.md
git commit -m "Document dataset storage and retrieval"
```

---

## SECTION B — DVC

### Q1. Using the cloakroom analogy, explain what `dvc add data.csv` puts where.

**Answer:**

`dvc add data.csv` performs the following operations:

1. Manages the actual dataset contents in the DVC cache.
2. Creates a small `data.csv.dvc` receipt file next to the dataset.
3. The receipt contains information such as the dataset hash, size and path.
4. The `.dvc` receipt is committed to Git, while the actual dataset is managed by DVC.

Git stores the receipt; DVC manages the actual data.

### Q2. A receipt contains `md5: ccd4653d...`, `size: 10783` and `path: delivery_times.csv`. A teammate edits ten CSV rows but runs no other command. What changes and why does Git see nothing to commit?

**Answer:**

The actual CSV file changes, but the `.dvc` receipt remains unchanged because `dvc add` has not been executed again.

Git sees nothing to commit because the CSV is ignored by Git and the receipt has not changed.

After editing, the teammate must run:

```bash
dvc add delivery_times.csv
```

This updates the receipt with the new dataset fingerprint.

### Q3. Install DVC, initialize it, track the dataset and commit the receipt.

**Answer:**

Execute:

```bash
pip install dvc

git init

dvc init

dvc add data/delivery_times.csv

git add data/delivery_times.csv.dvc
git add data/.gitignore
git add .dvc

git commit -m "Track dataset using DVC"

git log --oneline
```

Example receipt structure (actual hash and size depend on the dataset):

```yaml
outs:
- md5: ccd4653d50a9b58b3d540335c0f31796
  size: 10783
  hash: md5
  path: delivery_times.csv
```

The `.dvc` receipt is committed to Git to track the dataset version.

---

## SECTION C — SWITCHING DATASET VERSIONS

### Q1. Why does restoring an old dataset require `git checkout` followed by `dvc checkout`? What happens if only the first command runs?

**Answer:**

Two commands are required because Git and DVC manage different things.

1. `git checkout` restores the old `.dvc` receipt from Git history.
2. `dvc checkout` restores the actual dataset according to that receipt.

If only `git checkout` runs, the receipt changes but the actual dataset may remain at its newer version.

### Q2. A receipt fingerprint changes from `ccd4653d...` (size 10783) to `71a3d897...` (size 11542). State what happened and write the commands to restore the older version.

**Answer:**

The dataset has changed. Its fingerprint and size are different, indicating that a new dataset version was created.

Commands:

```bash
git log --oneline

git checkout <old-commit-id>

dvc checkout
```

Here, `<old-commit-id>` is the Git commit containing the older `.dvc` receipt.

### Q3. Append five invented orders, create Version 2, then switch back to Version 1 and forward again.

**Answer:**

**Step 1: Add five new orders** to `data/delivery_times.csv`.

**Step 2: Create Version 2.**

```bash
dvc add data/delivery_times.csv

git add data/delivery_times.csv.dvc
git add data/.gitignore

git commit -m "Create dataset version 2"
```

**Step 3: Switch back to Version 1.**

```bash
git log --oneline

git checkout <version-1-commit-id>

dvc checkout
```

Verify row count:

```bash
python -c "import pandas as pd; print(len(pd.read_csv('data/delivery_times.csv')))"
```

**Step 4: Switch forward to Version 2.**

```bash
git checkout <version-2-commit-id>

dvc checkout
```

Run the same Python command again to verify the row count.

Expected observation:
- Version 1 contains the original number of records.
- Version 2 contains five additional records.

---

# FINAL QUICK REVISION — LECTURES 4 TO 6

| Topic | Must Remember |
|---|---|
| Logistic Regression | Probability-based classification |
| KNN | K nearest neighbours and majority voting |
| SVM | Maximum-margin decision boundary |
| Decision Tree | Single tree, can overfit |
| Random Forest | Multiple trees, voting/averaging |
| K-Means | Unsupervised clustering |
| Feature Scaling | Important for distance-based algorithms |
| Git | Tracks code history |
| GitHub | Hosts remote repositories |
| Working Directory | Where changes are made |
| Staging Area | Changes selected for commit |
| Commit | Saved snapshot |
| Branch | Independent development line |
| Pull Request | Request to merge changes |
| Merge Conflict | Conflicting changes need resolution |
| .gitignore | Excludes files from Git |
| DVC | Manages large dataset versions |
| .dvc receipt | Dataset version pointer |
| MD5 | Fingerprint of file contents |
| dvc add | Track dataset |
| dvc push | Upload data to remote |
| dvc pull | Download data from remote |
| dvc checkout | Restore selected dataset version |

## MOST IMPORTANT COMMANDS

```bash
# Git
git status
git add .
git commit -m "message"
git log --oneline
git switch -c feature
git push
git pull

# DVC
dvc init
dvc add data/delivery_times.csv
dvc push
dvc pull

# Dataset time travel
git checkout <commit-id>
dvc checkout
```

## FINAL EXAM TAKEAWAY

- Lecture 4: Understand ML algorithms, classification, decision trees, random forests and clustering.
- Lecture 5: Understand Git version control, commits, branches, Pull Requests, conflicts and `.gitignore`.
- Lecture 6: Understand why Git is unsuitable for large datasets, how DVC stores data versions and how to restore them.

**Golden rule:** Git manages code history, while DVC manages large dataset versions. Together, they make ML experiments reproducible.
