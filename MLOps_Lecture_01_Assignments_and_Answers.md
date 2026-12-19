# MLOps Lecture 01 — Assignment Questions and Answers

**Course:** SCSE3040 — Machine Learning Operations  
**Lecture:** 01 — Meet the Project: One Model, Twenty-Eight Lectures

---

## Section 1: The Running Project

### Q1. State the delivery-time problem. Explain inputs, output, user and MAE.

**Answer:**

The delivery-time predictor is a machine learning model that predicts how many minutes a food order will take to reach the customer.

**Inputs (Features):**

1. `distance_km` — Distance between restaurant and customer in kilometres.
2. `prep_time_min` — Food preparation time in minutes.
3. `traffic_level` — Traffic condition (1 = light, 2 = medium, 3 = heavy).
4. `rain` — Weather condition (0 = dry, 1 = raining).

**Output:** `delivery_min` — Predicted delivery time in minutes.

**User:** The food delivery application uses the prediction when a customer places an order.

**MAE (Mean Absolute Error):** MAE measures the average absolute difference between actual and predicted values.

\[
MAE = \frac{1}{n}\sum_{i=1}^{n}|Actual_i-Predicted_i|
\]

Lower MAE indicates better average prediction performance because the model makes smaller errors.

### Q2. Model A has MAE 4 and Model B has MAE 3 but makes 40-minute errors on rainy evenings. Which would you deploy?

**Answer:**

I would prefer Model A initially because it provides more consistent predictions. Although Model B has a lower overall MAE of 3 minutes, its 40-minute errors during rainy evenings can seriously affect customer satisfaction. Before deployment, I would investigate and improve Model B's performance under rainy conditions.

*Note: There is no single correct answer. The important part is defending the decision.*

### Q3. Write a one-page project brief for the delivery-time predictor.

**Answer:**

**Project Title:** Food Delivery-Time Predictor

**Problem Statement:**  
The objective is to develop a machine learning model that predicts the delivery time of food orders. The model will help food delivery applications provide estimated arrival times to customers.

**Input Features:**

| Feature | Description | Unit |
|---|---|---|
| `distance_km` | Distance from restaurant | Kilometres |
| `prep_time_min` | Food preparation time | Minutes |
| `traffic_level` | Traffic condition (1, 2, 3) | Encoded level |
| `rain` | Whether it is raining (0 or 1) | Binary value |

**Output:** `delivery_min` (minutes).

**Evaluation Metric:** MAE (Mean Absolute Error).

**Success Criteria:** The model should achieve low MAE and provide reliable predictions under different traffic and weather conditions.

**Failure Condition:** The project will be considered unsuccessful if the model consistently produces large prediction errors or unreliable delivery estimates in real-world conditions.

---

## Section 2: The Tools Map

### Q4. List the eight tools in order and explain their jobs. Which two are needed even with one user?

**Answer:**

| Order | Tool | Purpose |
|---:|---|---|
| 1 | Notebook | Explore data and train the model |
| 2 | Package | Organize code into reusable files |
| 3 | MLflow | Track experiments, parameters and metrics |
| 4 | FastAPI | Expose the model through an API |
| 5 | Docker | Package the application with dependencies |
| 6 | Kubernetes | Manage and scale containers |
| 7 | CI/CD | Automate testing and delivery |
| 8 | Monitoring | Track production model performance |

**Two tools still useful with one user:** Notebook and Package.

Notebook is useful for model development, while Package makes code reusable and maintainable even for a single user.

### Q5. Why is the statement "We already use Docker, so we do not need MLflow" incorrect?

**Answer:**

The statement is incorrect because Docker and MLflow perform different functions.

- **Docker** packages an application along with its dependencies into a container to ensure consistent execution across environments.
- **MLflow** tracks machine learning experiments, parameters, metrics and models.

Docker does not track model experiments, while MLflow does not package the entire application into a container.

Therefore, both tools are important and complement each other in an MLOps workflow.

### Q6. Draw the eight-tool workflow for the delivery-time predictor.

**Answer:**

1. **Notebook:** Explore delivery data and train the prediction model.
2. **Package:** Organize preprocessing and prediction code into reusable Python files.
3. **MLflow:** Record model parameters, training experiments and MAE scores.
4. **FastAPI:** Provide an API that accepts order details and returns predicted delivery time.
5. **Docker:** Package the API, model and dependencies into a container.
6. **Kubernetes:** Run multiple containers and replace failed instances.
7. **CI/CD:** Automatically test and deploy updated model application code.
8. **Monitoring:** Track prediction errors and detect performance degradation.

**Workflow:**

`Notebook → Package → MLflow → FastAPI → Docker → Kubernetes → CI/CD → Monitoring`

**Conclusion:** These eight tools help convert a machine learning model into a reliable production-ready application.

---

## Section 3: Your Environment

### Q7. Explain a virtual environment. When is Colab better and when is a laptop better?

**Answer:**

A virtual environment is an isolated Python environment that maintains separate libraries and dependencies for each project.

**Problem it solves:**  
Different projects may require different versions of the same library. A virtual environment prevents dependency conflicts between projects.

**Example:**

- Project A requires pandas 2.3.
- Project B requires pandas 1.5.

Virtual environments allow both projects to use their required versions independently.

**Colab is better when:**

- Starting quickly without installing Python locally.
- Performing early experiments using browser-based notebooks.

**Own laptop is better when:**

- Working with local files and Git.
- Managing virtual environments and dependencies.
- Developing projects that require a persistent local setup.

### Q8. A student installs pandas but gets ModuleNotFoundError. Explain the cause, confirmation commands and fix.

**Answer:**

**Most likely cause:** Pandas was installed in a different Python environment than the one used to execute the program. The virtual environment may not be activated.

**Confirmation commands (Windows):**

```bash
where python
python -m pip show pandas
python -m pip --version
```

These commands help identify which Python interpreter and pip installation are being used.

**Fix:**

```bash
cd mlops-starter-kit

.venv\Scripts\activate

python -m pip install pandas

python -c "import pandas; print('ready')"
```

Using `python -m pip` ensures that the package is installed through the pip associated with the selected Python interpreter.

### Q9. Set up the project environment, create `.gitignore` and commit changes.

**Answer:**

**Step 1: Clone the repository**

```bash
git clone <starter-kit-url>
cd mlops-starter-kit
```

**Step 2: Create a virtual environment**

```bash
python -m venv .venv
```

**Step 3: Activate the virtual environment (Windows)**

```bash
.venv\Scripts\activate
```

**Step 4: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 5: Verify installation**

```bash
python -c "import pandas, sklearn; print('ready')"
```

Expected output:

```text
ready
```

**Step 6: Create `.gitignore`**

Add the following entries:

```gitignore
.venv/
*.csv
```

This prevents virtual environment files and CSV datasets from being tracked by Git.

**Step 7: Commit changes**

```bash
git add .gitignore
git commit -m "Add gitignore for environment and datasets"
git push
```

**Step 8: Show installed packages**

```bash
pip list
```

The output of this command can be submitted as proof of the installed dependencies.

---

## Quick Revision — Important Points

| Topic | Key point |
|---|---|
| Project | Delivery-time prediction |
| Inputs | Distance, preparation time, traffic, rain |
| Output | Delivery time in minutes |
| Evaluation metric | MAE |
| MAE | Average absolute prediction error |
| Notebook | Explore and train |
| Package | Organize reusable code |
| MLflow | Track experiments |
| FastAPI | Expose model through an API |
| Docker | Package application |
| Kubernetes | Manage containers |
| CI/CD | Automate testing and delivery |
| Monitoring | Track production performance |
| Colab | Browser-based notebook |
| Virtual environment | Isolate dependencies |
| Git clone | Copy repository with history |
| `.gitignore` | Exclude files from Git tracking |

